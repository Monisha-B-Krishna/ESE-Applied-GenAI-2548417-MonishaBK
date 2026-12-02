# Running the project locally in VS Code (no GPU)

## 1. One-time setup (about 15 minutes)
1. Install **Python 3.11** from python.org (tick "Add Python to PATH").
2. In VS Code, install the **Python** and **Jupyter** extensions.
3. Open this folder in VS Code: File → Open Folder → `ESE-AppliedGenAI-2548417`.
4. Open a terminal (Ctrl + `) and run:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
   This downloads about 3 GB, so it takes some time.

## 2. Bring your Colab results from Google Drive (so nothing is retrained)
- In Google Drive, right-click `GenAI_ESE` → **Download** (it arrives as a zip). Unzip it **inside this folder**, so that you have:
  ```
  ESE-AppliedGenAI-2548417/GenAI_ESE/data/...
  ESE-AppliedGenAI-2548417/GenAI_ESE/models/gpt2_ft, cnn_classifier.keras, dcgan_generator.keras, vae_*.keras ...
  ESE-AppliedGenAI-2548417/GenAI_ESE/outputs/...
  ```
- The notebook automatically uses `./GenAI_ESE` when it is not on Colab.

## 3. Run
1. Open `ESE_AppliedGenAI_2548417_MonishaBK.ipynb`, click **Select Kernel** (top right) and choose **.venv**.
2. **Fast path (recommended, about 1 hour on CPU):** run the 3 Section 0 cells (parameters, install, imports), then scroll to **PHASE 3**. Click the **reload cell** and choose **Run cell and below**. Stable Diffusion is the slow part, about 1–2 minutes per image on CPU.
3. **Full run (about 2–3 hours on CPU):** click **Run All**.
4. The app opens in your browser at http://127.0.0.1:7860. It runs locally, so college Wi-Fi does not block it.

## 4. Commit to GitHub
Use the **Source Control** tab in VS Code (Ctrl+Shift+G): stage your changes, type a message, click **Commit**, then **Sync/Push**.
Do not commit the `GenAI_ESE/models` folder or `.venv` (both are in .gitignore).
