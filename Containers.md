There are two containers available for linux
**_Replay_** is a simple app to replay ATWAP performances. This is mostly intended as a demo. Doesn't need a gpu or LLM api_key, just replays one of a small set of built-in performance recordings. cute

_**alltheworldaplay**_ is the complete performance engine. It is configured to outsource primary LLM usage to OpenAI (4.1-mini) and voice to ElevenLabs. so run using

```
docker run --gpus all -e OPENAI_API_KEY="yourOpenAIkey" -e ELEVENLABS_API_KEY="yourElevenLabsKey" -p 8000:8000 -p 3000:3000 -p 5008:5008 alltheworldaplay
```

x86 / CUDA12. This latter is *very* compute / llm intensive, and has no progress indicators, so it may look like it is doing nothing for minutes at a time. Sorry. I've been pushing quality. Now time to prune for performance