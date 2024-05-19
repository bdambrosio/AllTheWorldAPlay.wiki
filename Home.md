Welcome to the AllTheWorldAPlay wiki!

This will grow, maybe. 
(what goes in wiki vs docs vs README anyway?)

**LLM:**
This is not a lightweight wrapper on your favorite RP fine-tune.
Characters have state, memories, needs, and intentions, all maintained by the LLM, often through meta-analysis of it's own output. The world ('Context') also has multiple evolving aspects to maintain.

I generally don't see good results with less than a 6 bit quant, even of the biggest models. I've gotten pretty good results with 8Bs like (both run 16 bit, but an 8bit quant would pbly work):
* Hermes-2-Theta-Llama-3-8B
* dolphin-2.9-llama3-8b (both run 16 bit, but an 8bit quant would pbly work)

I usually run with:
* dolphin-2.9.1-yi-1.5-34b-exl2 (my own 8 bit quant)


Oh, and yeah, sorry, no capability to follow an hf path, you have to download models yourself. I should fix that. If you need it, post an issue. Same with OpenAI/Anthropic(Claude)/Mistral - I have interfaces for all of them, but stripped them out along with lot's of other stuff to make this standalone port. 

Sorry about the custom server wrapper with no GGUF support, I'll fix that in upcoming releases, support for llama.cpp is pretty easy also. Holler if you want it.

