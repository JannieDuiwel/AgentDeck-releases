# AgentDeck

Local AI chat and agent workflows that run on **your own models** on your own PC (llama.cpp). No account, nothing leaves your machine.

## Install

1. Download **AgentDeck-Setup-x.y.z.exe** from the [latest release](../../releases/latest) and run it.
   Windows SmartScreen may say "unknown publisher" (the installer is not code-signed): click **More info → Run anyway**.
2. Put your `.gguf` model files in `C:\Users\<you>\AgentDeck\models` (the app opens this folder for you on first start).
3. In AgentDeck choose **Models → Rescan models**, then open the chat.

Your models, chats and files live in `C:\Users\<you>\AgentDeck` and are never touched by updates or uninstalling.

## Updates

AgentDeck checks this repo for new versions, but never downloads, installs or restarts without asking you first. If a chat answer or a workflow run is working, the question tells you what an install would stop.

## Model used in development

Qwen3.6-35B-A3B (HauhauCS build, with image support):

- Model: [Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q4_K_P.gguf](https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive/resolve/main/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-Q4_K_P.gguf) (23.4 GB)
- Image file (keep it next to the model, the name must contain `mmproj`): [mmproj-Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-f16.gguf](https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive/resolve/main/mmproj-Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive-f16.gguf) (0.9 GB)
- Model page: https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive

Any other `.gguf` chat model works too.
