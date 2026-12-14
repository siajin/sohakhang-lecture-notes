# Sohakhaeng Lecture Notes

[Open Sohakhaeng](https://sohakhang-app.siajin12.chatgpt.site/)

**Turn lecture slides into explanations you can study from.**

[한국어 안내](README.ko.md) · [Copy the prompt](skills/lecture-notes/references/explanation-prompt.md) · [Example input](examples/activation-functions-source.md) → [Example notes](examples/activation-functions-notes.md)

An open Markdown prompt and agent skill developed from Sohakhaeng's lecture-note writing principles. It keeps the conditions, equations, code and relationships that a short summary can lose.

## Try it in one minute

1. Open the explanation prompt above and copy it into your assistant.
2. Attach a lecture PDF you are permitted to process.
3. Ask: “Explain pages 1–6 in Korean. Keep equations, exceptions and source pages. Save as lecture-notes.md.”

For Codex, copy `skills/lecture-notes` into `~/.codex/skills/lecture-notes` and invoke `$lecture-notes`. Other assistants can use the plain Markdown prompt; host-specific skill loading differs. No package installation or separate API key is required by this repository. Your assistant's own usage limits and fees still apply.

## What it preserves

- Conditions and exceptions that change the meaning.
- Tables, equations, code and meaningful diagram relationships.
- Explanations connected to the source pages.
- A natural structure chosen for the material, rather than a fixed template for every topic.

See the [four quality criteria](skills/lecture-notes/references/quality-rubric.md). The supplied example is authored documentation, not a model benchmark. This standalone skill does not reproduce the app's PDF pipeline, concept tree UI, storage or measured generation costs.

## How we tested the guidance in Sohakhaeng

Four reviewers scored notes from six courses and discussed where their criteria diverged. After tuning the LLM judge with TextGrad on five courses at a time, the correlation between held-out note means and human scores rose from 0.871 to 0.962. In a separate comparison, retrieving subject-specific instructions reduced fixed prompt tokens by 28.1% across 53 requests (2.23% of total input). In a 19-request mathematics run, caching reused 89.5% of fixed instruction tokens (4.51% of total input).

These measurements are from the full service. This repository distributes the standalone writing prompt, rubric and examples. [Korean experiment summary](README.ko.md) · [Portfolio and evaluation tables](https://siajin-ai-research.siajin12.chatgpt.site/#sohakhaeng)

## Contribute

Useful feedback includes a small source excerpt you can legally share, the resulting explanation, and the missing condition or unclear passage. See [CONTRIBUTING.md](CONTRIBUTING.md). Do not post private lecture files or personal information.

If this helps you understand your course material, a star helps other students find it.

## Origin and license

See [PROVENANCE.md](PROVENANCE.md). MIT licensed for this repository's prompt, skill and original examples. Uploaded lecture materials retain their own rights.
