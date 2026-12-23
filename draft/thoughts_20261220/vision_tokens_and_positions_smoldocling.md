# From Text Tokens to Vision Tokens: SmolDocling, Step by Step

*Study draft — December 21, 2026 · Companion to Token Monster and the SmolOCR project*

> **Our question:** We already learned how a Transformer turns text into token embeddings and adds or applies position information. How does a vision-language model do the same thing with a document image, and how do image features end up inside a language model?

**Status:** This is a source-checked architecture walkthrough, **not yet an execution trace**. The shapes below describe the published `SmolDocling-256M-preview` configuration for **one full 512 × 512 processed image tile**. A real page can be represented by multiple tiles, so its total number of visual tokens varies with preprocessing.

## 1. Begin with the text model we already understand

In our [Token Monster notebook](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Token_Monster_Notes_first_half.ipynb), we worked through three separate steps:

1. **Tokenization:** a text tokenizer, such as byte-pair encoding (BPE), converts a string to a list of *integer vocabulary IDs*. The tokenizer is a preprocessing component, not the attention mechanism itself.
2. **Token embedding:** an embedding table looks up a learned vector for each integer ID. Six tokens become six vectors: `E ∈ R^(6 × d)`.
3. **Position:** in our original Transformer example, we add a sinusoidal positional matrix elementwise: `X = E + PE`. In the later RoPE example, position instead rotates queries and keys within attention; we do **not** add that RoPE rotation as another input embedding.

Our familiar sentence was:

```text
position       0     1     2     3     4     5
token         the   cat   sat   on    the   mat

token IDs -> token embedding lookup -> E (6 × d)
                                      + PE (6 × d)  [additive example]
                                      = X (6 × d)
                                      -> Transformer attention
```

The two occurrences of `the` have the same initial token embedding but different positional information. **What is here?** and **Where is it?** are separate questions. This distinction carries over to images.

### The crucial difference

An image is not ordinarily passed through BPE to obtain one vocabulary ID per patch. A vision encoder usually starts with **pixel arrays and a learned patch-projection operation**, which produces **continuous floating-point vectors**. These are also called *visual tokens*, but they are not words from the language model's tokenizer vocabulary.

## 2. The actual SmolDocling model we are studying

We will use [SmolDocling-256M-preview](https://huggingface.co/docling-project/SmolDocling-256M-preview), a document-conversion model based on SmolVLM-256M and the Idefics3 architecture. Its major components are:

- **Vision encoder:** SigLIP-base-family vision transformer, with 16 × 16 image patches and 768-dimensional visual features.
- **Vision-to-language connector:** a 4 × 4 spatial-to-channel rearrangement (*pixel shuffle*), followed by a learned linear projection.
- **Language decoder:** SmolLM2-135M-family autoregressive Transformer, whose embedding width is 576.
- **Output:** text tokens that form **DocTags**, a structured description of document content and layout, rather than an image reconstructed pixel by pixel.

These details come from the checkpoint's [model config](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/config.json), [processor config](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/processor_config.json), [image preprocessor config](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/preprocessor_config.json), and the [SmolDocling paper](https://arxiv.org/abs/2503.11576).

### Whole pipeline

```text
Document page image
        |
        v
Resize / normalize / optionally split into crops
        |
        v
One 512 × 512 RGB tile  (3, 512, 512)
        |
        v
16 × 16 patch projection  ->  32 × 32 = 1,024 patch vectors
                               each 768 numbers
        |
        v
Add LEARNED VISUAL POSITION embeddings
        |
        v
SigLIP vision Transformer (bidirectional self-attention)
        |
        v
1,024 contextual vectors, each width 768
        |
        v
4 × 4 pixel shuffle / spatial-to-channel rearrangement
        |
        v
8 × 8 = 64 visual vectors, each width 16 × 768 = 12,288
        |
        v
Learned linear connector: 12,288 -> 576
        |
        v
64 visual vectors in SmolLM2's embedding space
        |
        + <--- tokenized text prompt, e.g. "Convert this page to docling."
        |
        v
One combined sequence (visual embeddings + text embeddings)
        |
        v
SmolLM2 autoregressive decoder (sequence position / RoPE)
        |
        v
Next-token predictions -> DocTags -> Docling document
```

**Do not interpret 64 as the fixed number of tokens for an entire document page.** The value **64 is per 512 × 512 tile** in this configuration. The image processor has `do_image_splitting: true` and can supply a global view and multiple sub-images; the crop count depends on the page size, shape, and processor behavior.

## 3. Step-by-step: how one image becomes Transformer inputs

### Step 0 — Start with pixel values, not a token vocabulary

Imagine a scanned page containing a title, a paragraph, and a two-column table. The input is an image with height, width, and RGB channels, rather than the text `"the cat sat on the mat"`.

SmolDocling's image processor converts to RGB, resizes, rescales and normalizes pixel values, pads where needed, and has image splitting enabled. We focus on **one 512 × 512 crop** after preprocessing:

\[
I\in\mathbb{R}^{3\times512\times512}.
\]

Unlike text BPE, we have **not** assigned discrete IDs to the letters or words visible on that page. We have only prepared numerical pixel values.

### Step 1 — Patchify and project pixels to embeddings

The SigLIP vision embedding layer uses a convolution whose kernel size **and stride are both 16**. This is equivalent to applying one shared learned linear map to each non-overlapping 16 × 16 RGB patch.

Each patch has `16 × 16 × 3 = 768` scalar pixel-channel values. The vision network produces a **768-dimensional embedding** from each patch; the equal input/output number in this particular example is coincidental, not a requirement of patchification.

\[
N_{\mathrm{patches}}=
\left(\frac{512}{16}\right)
\left(\frac{512}{16}\right)
=32\times32=1024.
\]

\[
E_{\mathrm{patch}}\in\mathbb{R}^{1024\times768}.
\]

Think of the page as a 32-by-32 grid of small image regions. One region may contain parts of a letter, a line, whitespace, or a table border. **A patch is not necessarily a character or a word.** A word often spans several patches.

### Step 2 — Give every patch its location

A patch embedding tells the model something about **what the patch looks like**. As in our Token Monster notes, the Transformer also needs information about **where it came from**.

For a square 32 × 32 grid we can identify patch coordinates using:

\[
(r,c),\qquad 0\le r,c<32.
\]

A convenient flattened spatial ID is:

\[
p = 32r+c.
\]

For example:

```text
top-left:       (row 0, column 0)  -> p = 0
one step right: (row 0, column 1)  -> p = 1
one step down:  (row 1, column 0)  -> p = 32
bottom-right:   (row 31, col 31)   -> p = 1023
```

**SmolDocling's vision encoder uses a learned absolute positional embedding table**, not the fixed sinusoidal formula we implemented for the original text Transformer. The conceptual input is:

\[
x_{r,c}=e_{r,c}+P[p(r,c)], \qquad
X_{\mathrm{vision}}\in\mathbb{R}^{1024\times768}.
\]

The real Idefics3 implementation also handles valid patches in non-square or padded images: it maps normalized row and column coordinates into learned position buckets, rather than blindly assuming every tile has an unpadded 32 × 32 grid. The square example above is the simplest case.

**Connection to Token Monster:** This is the vision-side counterpart of `X = E + PE`, with **learned spatial position vectors** replacing our **fixed sine/cosine sequence vectors**. It is **not** 2D RoPE in this checkpoint's vision embedding layer.

### Step 3 — Let the vision Transformer contextualize patches

Next the 1,024 position-aware patch vectors pass through the SigLIP vision Transformer.

Like text attention, every position produces queries, keys, and values:

\[
Q=X_{\mathrm{vision}}W_Q,\quad
K=X_{\mathrm{vision}}W_K,\quad
V=X_{\mathrm{vision}}W_V.
\]

The vision encoder uses **bidirectional self-attention**: a patch can attend to patches anywhere else in the image. This differs from the **causally masked** language decoder, which must not inspect future output tokens during generation.

For OCR, this matters. A tiny ambiguous mark might be recognized better when a patch attends to neighboring letters, the text line, and table boundaries. After attention layers, each visual vector describes its region **in context**, not merely its original 16 × 16 pixels.

Output shape for our full tile remains:

\[
H_{\mathrm{vision}}\in\mathbb{R}^{1024\times768}.
\]

### Step 4 — Compress the sequence using a 4 × 4 pixel shuffle

Sending 1,024 visual tokens from each tile straight into a small language model would make the combined sequence costly. SmolDocling uses a **scale factor of 4** for spatial-to-channel rearrangement.

Take neighboring **4 × 4 = 16** vision vectors and rearrange their numbers into one wider vector:

\[
32\times32\times768
\longrightarrow
8\times8\times(16\cdot768).
\]

So:

\[
1024\times768
\longrightarrow
64\times12288.
\]

- The number of visual sequence positions falls **16-fold**: 1,024 -> 64.
- The feature width increases **16-fold**: 768 -> 12,288.
- This **rearrangement itself** preserves the feature values; it is not simple averaging. The next projection is learned and need not preserve all information.

The new super-patch groups information from a 4 × 4 neighborhood of encoder patches—equivalent to a **64 × 64 pixel region** in the original 512-pixel tile. Spatial relationships already entered the encoder through learned position embeddings, and local ordering also matters in the rearranged channels.

**Important:** The paper illustrates this at a high level as projection and pooling. For the concrete 256M checkpoint, the model code and config specify **pixel shuffle followed by a projection**. Those are the operations we should inspect when we run the model.

### Step 5 — Project visual features into the language model's vector space

Our 64 super-patch vectors are still **12,288 numbers wide**. But SmolLM2's input embedding width is only **576**.

The learned connector maps each visual vector to that width:

\[
W_{\mathrm{connector}}\in\mathbb{R}^{12288\times576},
\qquad
Z_{\mathrm{image}}=H_{\mathrm{shuffled}}W_{\mathrm{connector}}.
\]

Therefore:

\[
Z_{\mathrm{image}}\in\mathbb{R}^{64\times576}.
\]

Now the visual representations have the right shape to sit alongside text-token embeddings. The projector does **not** turn an image patch into a BPE integer ID; it converts a **continuous visual feature vector into a continuous language-model-width feature vector**.

### Step 6 — Combine prompt text and image features

The text side still uses ordinary tokenization and embedding lookup. For example, the model card uses the prompt:

```text
Convert this page to docling.
```

Its processor builds a chat-template input that includes text token IDs and **image placeholder positions**. The model computes the vision features and **replaces the placeholder embedding positions** with the projected visual vectors.

Conceptually:

```text
text prompt IDs         -> embedding table -> vectors width 576
image pixels            -> vision pipeline -> vectors width 576

assembled multimodal sequence:
[chat/prompt vectors] [visual vectors (64 per tile)] [other prompt vectors]
                                |
                                v
                      SmolLM2 decoder
```

The **image placeholder token ID** is a synchronization marker in the text-side input; it does **not** mean that each patch has become a discrete word in a 49,280-token vocabulary.

If there are `m` full-size processed tiles, they contribute approximately `64m` visual feature positions, plus text and any special tokens. Exact lengths depend on the image processor, image shapes, and chat template.

### Step 7 — A second positional system operates in the decoder

We have now reached the distinction this study was designed to clarify:

**First positional system: image space.** SigLIP's learned position embeddings describe patch locations **within processed image tiles**, before the vision encoder and connector.

**Second positional system: language-model sequence space.** SmolLM2 uses **RoPE** in its language attention. Its positions apply to the **assembled sequence** of image-feature slots, text-prompt slots, and subsequently generated text. RoPE affects the decoder's queries and keys, just as we studied in Token Monster.

These two positions do different jobs:

- The vision encoder's position answers **where is this patch in the tile?**
- The language decoder's position answers **where is this embedding in the multimodal sequence?**

They are **not interchangeable**. A 1D sequence position alone is not a full document coordinate. Multiple image crops, their layout, and the vision features determine how page information is represented.

### Step 8 — Generate DocTags, not pixels

Finally, the language model predicts output **text tokens autoregressively**, one token at a time. In SmolDocling, these form **DocTags**, a compact structure encoding content and document layout.

For example, the output may contain text blocks, table structures, formulas, and location tags. **DocTag location tokens are generated structured document annotations, not the same objects as the SigLIP positional embeddings.**

Docling can convert the generated DocTags into a `DoclingDocument` and export Markdown, HTML, or JSON. This is why a model can accept pixels but produce a structured document.

## 4. Keep the tensor shapes together

For **one full 512 × 512 tile**, excluding batch dimension:

| Stage | Shape | Meaning |
| --- | --- | --- |
| RGB input | `3 × 512 × 512` | Normalized pixels |
| Patch grid | `32 × 32` | 16-pixel strides |
| Projected patch features | `1024 × 768` | Continuous vectors, not BPE IDs |
| After learned visual positions | `1024 × 768` | Content + spatial location |
| SigLIP output | `1024 × 768` | Contextual visual features |
| 4 × 4 rearrangement | `64 × 12288` | Fewer, wider visual positions |
| Linear connector | `64 × 576` | LLM-compatible visual embeddings |
| Mixed decoder input | `(T_text + 64m + specials) × 576` | `m` processed full tiles; schematic |
| Decoder output | Generated token IDs | DocTags sequence |

**One sentence to remember:** *Text tokenization creates discrete vocabulary IDs before embedding lookup; vision patchification creates continuous vectors directly, then positional information and attention make those patches useful to a language model.*

## 5. Compare it with the planned SmolOCR architecture

We are using **SmolDocling as a working reference**, not claiming our [SmolOCR project](https://github.com/xqzr2000/Russells_SmolOCR) already implements the same architecture.

| Question | SmolDocling-256M-preview | Our planned SmolOCR |
| --- | --- | --- |
| Vision backbone | SigLIP base, patch 16 | SigLIP2 So400m, patch 16 |
| Tile size | 512 × 512 | 512 × 512 |
| Raw patch positions per tile | 1,024 | 1,024 |
| Patch feature width | 768 | 1,152 |
| Spatial grouping | 4 × 4 | 2 × 2 |
| Visual tokens per full tile | **64** | **256** |
| Width after grouping | 12,288 | 4,608 |
| Projected LLM width | 576 | 2,048 |
| Language backbone | SmolLM2-135M family | SmolLM2-1.7B |
| Main output | DocTags for full-page document structure | Planned crop-level text / HTML / LaTeX |
| Status | Published model | Phase 0 plan; not trained |

The **token budget tradeoff** is already visible: we plan to retain four times as many visual positions per tile (256 rather than 64), giving the decoder more spatial detail but longer sequences and higher cost. This is a **design choice to test**, not a proven accuracy advantage.

## 6. What we should verify when we actually run SmolDocling

We can turn this note into an executable notebook exercise in the SmolOCR project:

1. Load a small scanned page using `AutoProcessor.from_pretrained("docling-project/SmolDocling-256M-preview")`. Record the raw image size and the preprocessed `pixel_values.shape`, including the **number of image crops**.
2. Check `config.vision_config.image_size`, `patch_size`, `hidden_size`, `config.scale_factor`, and `config.text_config.hidden_size`. Predict **1,024 -> 64** and **12,288 -> 576** before inspecting intermediate tensors.
3. Find the learned `position_embedding` in the Idefics3/SmolVLM vision embedding implementation. Look for the patch projection, row/column position buckets, and the **elementwise addition**.
4. Capture the vision-encoder output and connector output for one **full** tile; compare measured tensor shapes to the table.
5. Inspect the image placeholder count in `input_ids` and verify how vision features are inserted. Do **not** confuse placeholder token IDs with a learned patch vocabulary.
6. Run a one-page DocTags prediction. Compare its generated structure and bounding boxes to the input page. Check which errors come from OCR, page layout, crop handling, or DocTags generation.
7. Repeat with a larger or narrow page. Does image splitting change the number of crops, vision features, and the decoder's prefill length?

**A useful small experiment:** Keep the model fixed and compare the number of processed crops, visual token positions, latency, and extracted content for a simple text block versus a page with tiny text and a complex table. Record actual measurements rather than guessing from input resolution.

### Three questions to check our understanding

1. Why does `1024 × 768` become `64 × 12288` before the projector? What, exactly, is being rearranged?
2. What is the difference between **SigLIP's learned spatial position embedding** and **SmolLM2's RoPE**?
3. Why is a DocTags location token neither a BPE representation of a pixel nor a patch-position embedding?

## Who we are

We are **Russell and AI collaborators**, working together to learn how transformers and multimodal models actually operate. Russell selected the learning question and projects, supplied the earlier Token Monster study path, and will test this explanation during SmolOCR experiments. ChatGPT researched the public SmolDocling configuration and implementation and prepared this initial draft. We use **we** for our shared investigation, while Russell's first-person reflections remain his own. This draft does not imply that Russell or an AI agent has already run or trained SmolDocling as part of this note.

## Sources and code to inspect

- **Our previous study notebook:** [Token_Monster_Notes_first_half.ipynb](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Token_Monster_Notes_first_half.ipynb) — BPE, token embeddings, `X = E + PE`, sinusoidal PE, and RoPE.
- **Our follow-on project:** [Russells_SmolOCR README](https://github.com/xqzr2000/Russells_SmolOCR/blob/main/README.md) — proposed SigLIP2 / projector / SmolLM2 system and training status.
- **Model card:** [SmolDocling-256M-preview](https://huggingface.co/docling-project/SmolDocling-256M-preview) — prompt examples, DocTags, and model lineage.
- **Checkpoint architecture:** [config.json](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/config.json) — 512-pixel vision size, 16-pixel patches, 768 vision width, 4× scale, 576 text width.
- **Text/visual slot count:** [processor_config.json](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/processor_config.json) — 64 image slots per processed tile.
- **Image preparation:** [preprocessor_config.json](https://huggingface.co/docling-project/SmolDocling-256M-preview/blob/main/preprocessor_config.json) — resizing, normalization, padding, and image splitting.
- **Implementation:** [Idefics3 vision and connector source](https://github.com/huggingface/transformers/blob/main/src/transformers/models/idefics3/modeling_idefics3.py) and [SmolVLM implementation](https://github.com/huggingface/transformers/blob/main/src/transformers/models/smolvlm/modeling_smolvlm.py) — patch embedding, learned positional vectors, pixel shuffle, projection, and multimodal merge.
- **Research paper:** [Nassar et al., *SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion* (2025)](https://arxiv.org/abs/2503.11576).

---

*Next revision: replace the source-derived shape table with observed intermediate tensors from a reproducible SmolDocling walkthrough in SmolOCR.*
