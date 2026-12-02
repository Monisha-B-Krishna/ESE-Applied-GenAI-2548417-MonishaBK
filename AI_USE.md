# AI_USE.md — Declaration of AI tool use
**Student:** Monisha B K · 2548417 · 5MDS B · MDS510A-5 Applied Generative AI (ESE)

| # | Tool | Where used | Prompt (summary) | What I kept | What I changed / checked |
|---|------|-----------|------------------|-------------|--------------------------|
| 1 | Claude (Anthropic) | Project planning | "Go through the ESE sheet as an AI-engineering and healthcare expert and give a structured step-by-step plan" | Phase plan and task order | Ran the plan phase by phase in Colab |
| 2 | Claude (Anthropic) | Notebook: Subsection 1 (corpus, tokenisers, own top-k sampler, fine-tuning, BERT) | "Build the Phase 1 notebook with my personal parameters" | Code skeleton | Ran it on Colab T4, checked every output against the brief |
| 3 | Claude (Anthropic) | Notebook: Subsection 2 (GAN → DCGAN, β-VAE, twist GIF, diffusion, Stable Diffusion, CNN, copying check, model card) | "Build Phase 2 and Phase 3" | Code skeleton | Ran it, inspected grids and tables |
| 4 | Claude (Anthropic) | `own_sentences.txt` | "Give me the sentences as well" | Draft of 55 sentences | *(fill in: which sentences I rewrote in my own words)* |
| 5 | Claude (Anthropic) | Gradio integration app | "Gradio is not working on my college Wi-Fi" | App cell | See corrections 1–3 |
| 6 | Claude (Anthropic) | Report draft | "Draft the report from my results" | Structure and draft text | *(fill in: what I edited)* |

## Places where the AI's output had to be corrected
1. **The app was not reachable.** The first app code used a `gradio.live` share link, which my college network blocks. I reported the failure, and we changed it to serve the app through Colab's own port proxy (`serve_kernel_port_as_iframe`).
2. **The safety checker returned black images.** The first Stable Diffusion code had no handling for safety-checker false positives: 7 of the 20 images came back black. I added a negative prompt, plus an automatic retry with the next seed in the app.
3. **The app image did not display.** In Colab's proxy, the app showed a broken-image icon, because Gradio serves image files by URL. I changed the output to an HTML image embedded as base64, which then displayed correctly.
4. *(Optional: anything else I changed myself, e.g. a parameter or a report sentence.)*

## Written by me
- Hand-written VAE reparameterisation working (scanned)
- My edits to `own_sentences.txt` and to the report
