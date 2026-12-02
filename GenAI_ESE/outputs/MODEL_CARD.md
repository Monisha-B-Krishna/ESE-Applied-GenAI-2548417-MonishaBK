# Model Card — Health Education Text and Image Generation Assistant
**Author:** Monisha B K (2548417, 5MDS B) · MDS510A-5 Applied Generative AI · Seed 8417

## Intended use
Educational illustration of breast-health concepts for students and the general public: health-education text and **illustrative** ultrasound-style images.
**Out of scope:** diagnosis, screening, treatment or prescription decisions; any clinical or patient-facing use; training clinical AI on these synthetic images.

## Models
- GPT-2 small, fine-tuned on MedlinePlus + my own sentences (lr 5e-05, 2 epochs). Validation perplexity 34.81 → 11.9.
- BERT-base (pretrained): mean-pooled embeddings; on-domain classifier accuracy 0.994.
- DCGAN (latent 64) and convolutional β-VAE (β = 2.0), trained from scratch on BreastMNIST at 32×32.
- Stable Diffusion v1.5 (pretrained), prompts written by my fine-tuned GPT-2.
- CNN classifier: test accuracy 0.763, balanced accuracy 0.582 (majority baseline 0.731).

## Data
MedlinePlus Health Topics (NLM, public domain). BreastMNIST (MedMNIST v2, CC BY 4.0), derived from Al-Dhabyani et al. 2020 (Baheya Hospital, Cairo, Egypt, 2018; women aged 25–75).

## Bias
- Images come from **one hospital, one country and one scanner setup**, so they may not represent other populations, machines or imaging protocols.
- The classes are imbalanced (~27 % malignant), so models lean toward predicting "benign"; balanced accuracy is reported for this reason.
- At 32×32 resolution, fine diagnostic detail is lost. The text corpus is English-only and U.S.-centred.
- Stable Diffusion reflects its web-scale training data, not real ultrasound physics.

## Misuse risks
- Synthetic medical images could be passed off as real scans (fraud, misinformation, fake datasets).
- Generated text can sound authoritative while being medically wrong.
- Mitigations: a disclaimer on every output, app refusal of diagnosis or treatment requests, a copying check (0 of 50 images flagged), and clear "synthetic" labelling.

## Limitations
- Tiny dataset of 546 training images, so GAN instability is likely and the VAE is blurry.
- The CNN judge itself is imperfect, so scores on generated images are only indicative.
- GPT-2 small can hallucinate facts. Stable Diffusion images are not medically valid. There has been no clinical validation.

**Educational illustration only — not for diagnosis, treatment or prescription.**
