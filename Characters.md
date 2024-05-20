This is what a play file looks like. 
It's probably out of date, look at lost.py in src for latest.
Read the comments carefully about what various parts of the text do, this is the closest thing to documentation at the moment.

Note that for now, the image generator only looks at 77 tokens of input, so the parts of character and world dscp (the first sentence or two) must be concise:

```python
# the first 2 sentences of character descriptions are sent to the image generator,
# so put essential elements of physical description there!
# Note - formatting for easy readme, you don't need to line-break!
S = agh.Character("Samantha", """You are a pretty young Sicilian woman.
You are intelligent, introspective, philosophical and a bit of a romantic.
You love the outdoors and hiking, and are comfortable on long treks.
You are also very informal, chatty, and a bit playful/flirty when relaxed.""")

# Optional - you can initialize character physical state.
# still sorting through states vs drives vs needs, this WILL change!
# But again, no need to initialize unless you want to.
# Just a string of comma separated terms.
S.physical_state="groggy, confused"

# Optional - initialize character thought process!
# format for now is 'You' , 'think', and a string for the thought you want to put into the character's head.
# again, no need for line breaks, I just put them in for readme
S.add_to_history('You', 'think', "This is very very strange.
Where am i? I'm near panic. Who is this guy?
How did I get here?""")

... see lost.py for Joe's character...

# first sentence of context is part of character description for image generation,
# should be very short and scene-descriptive, image-gen can only accept 77 tokens total.
W = agh.Context([S, J], """A temperate, mixed forest-pairie landscape with no buildings, roads, or other signs of humananity.
It is a early morning on what seems like it will be a warm, sunny day.""")

# Not everyone can afford to run image-gen locally, so pick one.
# dall-e-2 has long lag, so it only regens an image 1 out of 7 calls (random).
# And, of course, you need an openai account: set OS.env OPENAI_API_KEY 
#worldsim.IMAGEGENERATOR = 'dall-e-2'
worldsim.IMAGEGENERATOR = 'tti_serve'

# and finally, start the scenario!
worldsim.main(context)
```
