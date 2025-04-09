Surprise! If you've read goal and task, not too much new here.

![image](https://raw.githubusercontent.com/bdambrosio/AllTheWorldAPlay/main/docs/images/CustomAct.png)

- as usual, leave Actors alone.
- Action is the exact text that will be performed, subject to engine whims. so if you specify an act of 'say' 'xyz' to 'Sam', the actor will say xyz to sam. What it will do after sam responds, well, Say starts a dialog that is out of your control in the short run.. Listen doesn't exist and will probably crash the system, I need to remove it.
- Reason isn't terribly important, it's mostly for character-generated acts so you can inspect motivation in the explore modal.
- Target is important, it should be a known character name in the play, spelled as it appears in the play file. Engine will attempt character resolution on the string, but it will probably fail if you try something fancy.
