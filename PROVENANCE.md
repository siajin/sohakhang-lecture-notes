# Provenance

Prepared 2026-12-09 from Sohakhaeng commit `c488a99fb79a7446a0fe2a3e3d06d22c82e5135c`, the current deployed worker source identified during this preparation.

The active `course_rag.compose_prefix` assembles writing guidance from `guidelines/common.txt`, optional subject guidance, `latex.txt`, and an application output contract. The original common and LaTeX text is included unchanged for inspection; the standalone skill adapts the guidance for ordinary Markdown. In particular, the standalone prompt uses `$`/`$$` for broad Markdown compatibility, while the app's original LaTeX guidance uses `\(`/`\)` and `\[`/`\]`. Do not mix delimiters within an output.

The standalone skill omits app-specific NOTE_DATA records, automatic subject retrieval/embeddings, the historical STORM writing scaffold, PDF conversion, server storage and graph generation. It is not a reproduction of the full service pipeline and makes no claim to reproduce service benchmark scores or API cost.

The historical `educraft_d_markdown.v10.md` is also consulted for preservation rules; this is not the EduCraft paper's official implementation and no affiliation is claimed.

Examples are original authored documentation. No lecturer PDF, private user note, credential, production settings or patent draft is included.

## Original file hashes (SHA-256)

- `common.txt`: `a1ba5117b3003271858ab8477129c71568f4d651bc98f6823b9a6166d62a0e3e`
- `latex.txt`: `af8b39660d00b1152090245831778bae4bca514eb7e3f784fb1f7f6ba709b04c`
