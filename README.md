# Business Idea Council

A copy-paste prompt that pressure-tests a business idea by running a structured
**council of specialist personas** against it — instead of asking a single AI for a
blended, mush-of-the-middle opinion.

It runs on the **PCV framework (Panel, Critique, Verdict)**:

- **Layer 1 — Panel:** six specialists analyze the idea in isolation, each holding a
  single hard lens (JTBD, competitive strategy, unit economics, GTM/distribution,
  feasibility & risk, macro/timing). Each declares its bias and follows the same
  output contract.
- **Layer 2 — Critique:** the six outputs are anonymized (A–F), peer-reviewed and
  ranked on insight, specificity, and falsifiability, then a separate Red Team writes
  the strongest case for why the idea fails within 3 years.
- **Layer 3 — Verdict:** a Chairman weights the lenses by the idea's category (no
  arithmetic averaging), names the load-bearing argument, lists the open questions that
  would flip the verdict, steel-mans the red team, and renders the call:
  `STRONG GO` / `GO WITH MODIFICATIONS` / `NEEDS MORE DATA` / `PIVOT` / `KILL`.

## Usage

1. Open [Business Idea Council — Master Prompt.md](Business%20Idea%20Council%20—%20Master%20Prompt.md).
2. Copy the whole thing into a capable LLM (Claude, GPT, etc.).
3. Paste your idea into the `BUSINESS IDEA` block at the top and execute.

## Example

[pcv-sample-run.md](pcv-sample-run.md) is a complete run of the prompt against a sample
idea (an AI bookkeeping agent sold to small UK accountancy firms), showing every layer
through to the Chairman's verdict.

## License

[Business Idea Council](https://github.com/donalddominko/Business-Idea-Council)
© 2026 by [Donald Dominko](https://x.com/DonaldDominko) is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

You keep your business idea and the results you generate. I claim no rights over them,
and you don't need to credit this project or share them.

Text and data mining, including AI training, is reserved: it is permitted only under
the terms of the applicable licence or a separate licence. See [NOTICE](NOTICE).
