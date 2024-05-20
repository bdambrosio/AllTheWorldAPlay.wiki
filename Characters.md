This is what a play file looks like. 
It's probably out of date, look at lost.py in src for latest.
Read the comments carefully about what various parts of the text do, this is the closest thing to documentation at the moment.
Note that for now, the image generator only looks at 77 tokens of input, so the parts of character and world dscp (the first sentence or two) must be concise:

```python
import worldsim
import agh

# the goal of an agh testbed is how long the characters can hold your interest and create an interesting and complex narrative. This is a classic 'survivors' sci-fi scenario. 

# Create characters
# I like looking at pretty women. pbly because I'm male hetero oriented.
# Please change to suit your fancy.
# I find it disorienting for characters to change racial characteristics every time they are rendered.
# I'm of Sicilian descent (no, not Italian - family joke), hence Sicilian racial characteristics in this example.

S = agh.Character("Samanatha", "You are a pretty young Sicilian woman. You are intelligent, introspective, both philosophical and a bit of a romantic, and shy. You love the outdoors and hiking, and are comfortable on long treks. You are also very informal, chatty, and a bit playful/flirty when relaxed.")
S.physical_state="groggy, confused"
S.add_to_history('You', 'think', "This is very very strange. Where am i? I'm near panic. Who is this guy? How did I get here? Why can't I remember anything?")

J = agh.Character("Joe", "You are a young Sicilian male, intelligent, and self-sufficient. You are informal and goodhearted, also somewhat impulsive. You are strong, and think you love the outdoors, but are basically a nerd. Your name is Joe.")
# a bit of initialization to Joe's thinking. Not needed, but helps kick off the scenario
J.add_to_history("You", "think",  "Whoa. Where am I?. How did I get here? Why can't I remember anything? Who is this woman?")

# add a romantic thread. Doesn't work very well yet. One of my test drivers of agh, actually.
J.add_to_history("You", "think",  "Whoever she is pretty!")

# again, not necessary to initialize physical_state. It's a text string of comma-separated states, keep it short
J.physical_state="groggy, confused"

# World description
# two args: first is a list of the characters (objects, not names). Second is text description.
# first sentence of text description is used in character and world image generation, should be very short and scene-descriptive, image-gen can only accept 77 tokens total.
W = agh.Context([S, J],
            "It is morning in a temperate, mixed forest-pairie landscape. There an no buildings, roads, or other signs of human beings. It is a early morning on what seems like it will be a warm, sunny day.")

# get started
worldsim.main(W)

```