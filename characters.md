# Characters

![Characters](Images/characters.jpg)

Nine humanoid characters made from CC0 models (see `Third-Party Notices.txt`): five cartoon ones and four people in work clothes
(engineer, scientist, guard, technician). They idle, walk, run, strafe, go backwards, jump, fall, throw and have emotes. Hands
reach for what you carry and the head follows the view.

**Use your own (Mixamo, Asset Store...):** import the model, select it and run
`Tools > Multiplayer Template > Make Character From Selection`. It becomes humanoid, gets the shared Animator Controller,
is scaled to 1.8 m and is added to `Samples/Characters/CharacterSet.asset`, which is the list players choose from.
To use other clips, replace them in `Samples/Characters/TemplateCharacter.controller`. (Mixamo files may be used in
your game but not redistributed in a template, that is why none are included.)

**How it syncs:** animations are not sent. Every machine derives them from the motion it already receives, so the legs
always match the movement you see; only one-shot actions (jump, throw, emotes) travel as tiny messages. Ragdolls work the
same way: the network moves one "ball" and each machine drops its own limp body around it.
