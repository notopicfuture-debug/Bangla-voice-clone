# Bangla Voice Clone

A Google Colab notebook for zero-shot Bengali voice cloning using a user-provided reference recording and the F5-TTS OpenBible Bengali checkpoint.

## Open the notebook
[Open directly in Google Colab](https://colab.research.google.com/github/notopicfuture-debug/Bangla-voice-clone/blob/main/Bangla_Voice_Clone_Colab.ipynb)

## Android setup
1. Open the Colab link above in Chrome.
2. Sign in to Google if asked.
3. Select Runtime → Change runtime type → T4 GPU (if available).
4. Run each cell from top to bottom.
5. Upload a clear 5–10 second recording of your own voice, type the exact transcript, then enter the Bengali script.
6. Listen to and download the generated WAV audio.

## Model and license
This notebook uses `multilingual-tts/F5-TTS-OpenBible-Bengali`, a Bengali zero-shot TTS checkpoint. Its Hugging Face model card lists the license as **CC BY-SA 4.0**. Read and comply with the attribution and ShareAlike terms before redistributing model-derived material or publishing a project based on it. Cite OpenBibleTTS and the model contributors as described by the model card.

Model card: https://huggingface.co/multilingual-tts/F5-TTS-OpenBible-Bengali

## Limitations
- Colab's free GPU is not guaranteed; CPU generation may be very slow.
- The notebook has not been run against your personal recording yet. Audio quality and Bengali pronunciation must be checked by listening.
- Use only your own voice or a voice you have explicit permission to clone. Never impersonate or deceive.
- Output is WAV; it can be converted to MP3 in a later step.
