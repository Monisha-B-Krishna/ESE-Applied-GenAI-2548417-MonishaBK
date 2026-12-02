# AI_USE.md — Declaration of AI tool use
**Student:** Monisha B K · 2548417 · 5MDS B · MDS510A-5 Applied Generative AI (ESE)

| # | Tool | Where used | Prompt (summary) | What I kept | What I changed / checked |
|---|------|-----------|------------------|-------------|--------------------------|
| 1 | Claude (Anthropic) | Project planning | "Go through the ESE sheet as an AI-engineering and healthcare expert and give a structured step-by-step plan" | Phase plan and task order | Ran the plan phase by phase in Colab |
| 2 | Claude (Anthropic) | Notebook: Subsection 1 (corpus, tokenisers, own top-k sampler, fine-tuning, BERT) | "Build the Phase 1 notebook with my personal parameters" | Code skeleton | Ran it on Colab T4, checked every output against the brief |
| 3 | Claude (Anthropic) | Notebook: Subsection 2 (GAN → DCGAN, β-VAE, twist GIF, diffusion, Stable Diffusion, CNN, copying check, model card) | "Build Phase 2 and Phase 3" | Code skeleton | Ran it, inspected grids and tables |
| 4 | Claude (Anthropic) | `own_sentences.txt` | "Give me the sentences as well" | Draft of 55 sentences | *(fill in: which sentences I rewrote in my own words)* |
| 5 | Claude (Anthropic) | Gradio integration app and guardrail | "Gradio is not working on my college Wi-Fi", "why are we hard-coding it, can't it be automatic" | App cell | See corrections 1–4 |
| 6 | Claude (Anthropic) | Upgrades (visual refiner, CNN threshold) | "Let's do the complete best project" | Upgrade cells | See corrections 5–6 |
| 7 | Claude (Anthropic) | Report draft | "Draft the report from my results" | Structure and draft text | *(fill in: what I edited)* |

## Places where the AI's output had to be corrected
1. **The app was not reachable.** The first app code used a `gradio.live` share link, which my college network blocks. I reported the failure, and we changed it to serve the app through Colab's own port proxy (`serve_kernel_port_as_iframe`).
2. **The safety checker returned black images.** The first Stable Diffusion code had no handling for safety-checker false positives: 7 of the 20 images came back black. I added a negative prompt, plus an automatic retry with the next seed in the app.
3. **The app image did not display.** In Colab's proxy, the app showed a broken-image icon, because Gradio serves image files by URL. I changed the output to an HTML image embedded as base64, which then displayed correctly.
4. **The guardrail could be bypassed.** By testing the app myself, I found that the keyword guardrail let through "Can you diagnoise my sacn", "what tablet shoudl i take" and "shoudl i use this knife". It also wrongly blocked "how does kidney look", because 'does' was read as 'dose'. I asked for an automatic approach instead of word lists. The guardrail was redesigned as an allowlist: a zero-shot intent classifier (BART-large-MNLI) plus a keyword backup. The cut-off was lowered from 0.5 to 0.3 after a valid malignant prompt was wrongly blocked. I also limited the scope to breast health, because my image models are trained only on breast ultrasound.
5. **The prompt refiner was weak.** I noticed that "refinement" only added a leaflet-style sentence ("can cause a lot of problems for your provider") plus a fixed style text. I added a second fine-tuning stage (Request → Visual description). In testing, prompts with visual descriptors went from 0 % to 100 %, with 0.93 class consistency on held-out requests and 0.63 on new phrasings.
6. **The CNN missed most malignant images.** I saw that its 76.3 % accuracy hid a malignant recall of only 0.19, barely above an "always benign" baseline (0.73). The decision threshold was tuned on the validation set (0.29), which raised malignant recall to 0.52 and balanced accuracy from 0.58 to 0.67. ROC-AUC is 0.74.
7. **Line-by-line bugs I caught.** When I pasted the guardrail edits, a refusal sentence ended up inside the intent labels, and the `refined = ...` line was indented under `return`, so it never ran. Both were found on review and fixed before the final run.

## Written by me
- Hand-written VAE reparameterisation working (scanned)
- My edits to `own_sentences.txt` and to the report
- All app testing (the prompts that exposed the guardrail bypasses)