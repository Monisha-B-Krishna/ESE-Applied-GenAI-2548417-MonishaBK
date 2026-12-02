# Health Education Text and Image Generation Assistant
**ESE · MDS510A-5 Applied Generative AI · Monisha B K (2548417, 5MDS B) · Domain: Healthcare**

> Educational illustration only — not for diagnosis, treatment or prescription.

## Personal parameters
Seed 8417 · top-k 20 · fine-tune LR 5e-5 · image 32 px · GAN latent 64 · VAE β 2 · diffusion T 250 (linear) · N 900 (full BreastMNIST train split) · Twist 2: VAE latent-walk GIF

## Data and licences
- Text: MedlinePlus Health Topics XML (U.S. National Library of Medicine), public domain. The A.D.A.M. encyclopedia is not used.
- Images: MedMNIST v2 BreastMNIST (CC BY 4.0). Yang et al., 2023; Al-Dhabyani et al., 2020.
- Models: GPT-2 small (MIT), bert-base-uncased (Apache 2.0), Stable Diffusion v1.5 (CreativeML OpenRAIL-M)

## Repository layout
```
notebooks/ESE_AppliedGenAI_2548417_MonishaBK.ipynb   main notebook (re-runs end to end on Colab T4)
data/own_sentences.txt                              my own ≥50 sentences
outputs/                                            figures, CSVs, results.json
app/app.py                                          Gradio integration app
report/                                             report PDF, model card, hand-written working
AI_USE.md                                           AI tool declaration
```

## How to run
Open the notebook in Colab, choose a T4 GPU, add `HF_TOKEN` in Colab Secrets, then Run all. Outputs and model weights are saved to `MyDrive/GenAI_ESE/`.
