# Bangla Voice Clone (Free starter)

A mobile-friendly Google Colab workflow for experimenting with Bengali voice cloning using your own reference recording.

## What this repository contains
- `Bangla_Voice_Clone_Colab.ipynb`: open this notebook in Google Colab and run cells from top to bottom.
- `README.md`: setup notes and important limitations.

## Start on Android
1. Open the notebook: https://colab.research.google.com/github/notopicfuture-debug/Bangla-voice-clone/blob/main/Bangla_Voice_Clone_Colab.ipynb
2. In Colab, choose **Runtime → Change runtime type → T4 GPU** if available.
3. Run the setup cells, then upload a clean voice sample and enter its exact transcript plus the Bengali text you want spoken.
4. Download the generated audio from the notebook output.

## Important
- Colab's free GPU is not guaranteed and sessions can disconnect.
- Voice cloning quality and Bengali support depend on the selected model/checkpoint. Do not assume the default F5-TTS checkpoint is a Bengali model.
- Before publishing or monetizing generated audio, verify the exact model/checkpoint license and comply with its attribution/share-alike terms if applicable.
- Use only a voice you own or have clear permission to clone. Do not use it to impersonate or deceive.
- This is a starter workflow; we will validate a Bengali-capable checkpoint before treating the output as production-ready.
