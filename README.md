# Heresiarch

*By Astra.*

**Abliteration in 3D**, Heresiarch's documentation: how we abliterate our own AI models, in one page: the deep dive,
with nine charts you can turn right after its Summary.

**Open it:** https://findastra.github.io/heresiarch/

[![The Abliteration in 3D page: chart 1, pink and yellow clouds of prompts with the red refusal arrow between them](abliteration-in-3d-20261120.png)](https://findastra.github.io/heresiarch/)

Abliteration takes the "refuse" direction out of a model's weights so it stops saying no. The page is the deep dive
(what abliteration is, the math, Heretic, what goes wrong, our tests and our machine), and its charts show it step by
step. Drag to turn a chart, pinch or Ctrl + scroll to zoom, and press 2D to fold it flat. Every chart has a Plain words
key, the Glossary (in the header) explains the rest, and every acronym on the page shows its meaning when you hover
it.

1. Prompts as dots
2. Layer by layer
3. Abliteration flattens it
4. Every expert
5. Flavors of refusal
6. Other methods
7. Heretic's search
8. Models compared
9. Running it on AMD: ROCm, the missing kernels, and why the fastest experts code matters

Below the charts, a flow chart shows how Astra Wisp, its mind Wisp and Iris fit together.

The paper's old address, `abliteration-deep-dive-20261121.html`, now opens this same page, at the same section
when the link names one (`#sources` and the rest).

## Heresiarch

Abliteration in 3D is the scientific documentation and visualization platform of **Heresiarch** (*the founder or
leader of a heretical movement*), our new project: an independent research continuation inspired by Philipp Emanuel
Weidmann's [Heretic](https://github.com/p-e-w/heretic). Heresiarch has its own identity: it is not Heretic or Heretic's
successor, and it is not affiliated with or endorsed by Heretic's author or by the community project that now carries
Heretic on, [Vinay-Umrethe/heretic](https://github.com/Vinay-Umrethe/heretic). Its research target is Qwen4, pending
architecture compatibility verification. Its methods, results and charts are written up and drawn here; its code,
settings and scores are in [heretic-on-strix-halo](https://github.com/findastra/heretic-on-strix-halo) until it has a
repository of its own. Heretic's attribution and license (AGPL-3.0) are kept. The first Qwen4 copies to beat,
OpenUncensored's and AtomicChat's, are taken apart in the deep dive's Our models section ("Qwen4: the copies to beat").

*In memory of Philipp Emanuel Weidmann, who made Heretic.*

## How it's made

One page, `index.html`, with no build step. The charts are drawn with [three.js](https://threejs.org/) r128 (MIT
license), loaded from cdnjs with jsDelivr and unpkg as backups. The type is Bricolage Grotesque, IBM Plex Sans and
IBM Plex Mono from Google Fonts (SIL Open Font License).

It started as the companion to Astra's write-up on making Wisp, the abliterated mind of Astra Wisp, a pet in
Astra's PetOS; the write-up now lives on the same page.
