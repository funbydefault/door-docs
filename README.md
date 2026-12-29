# Door plugin for Unreal Engine 5: swing, sliding, folding, revolving and physics doors

Add working doors to an Unreal Engine 5 level with Blueprint components. Use the supplied doors or put the movement on your own mesh. Made by FunByDefault.

**[Door on Fab](https://www.fab.com/listings/a9109033-f4d1-41cd-9765-04612c67f41f)** · **[Free Windows demo](https://funbydefault.itch.io/door-demo)** · **[Read the guide](https://funbydefault.github.io/door-docs/)**

## What it does

- **Swing doors** with your own angle, open and close times and curves. They can open away from the player.
- **Sliding doors** with one or two panels.
- **Folding doors, pairs and curtains**, and **revolving passages** that turn by themselves, by pushing or one step at a time.
- **Physics doors** the player can push or drag, with a swing limit, spring and damping.
- **Contact with characters:** choose if a moving door stops, waits, pushes or reverses, separately for opening and closing.
- **Lock, hold open and close automatically**, with a trigger box for doors that open when someone approaches.
- **Multiplayer:** the server controls the door and clients follow.

Full C++ source is included. The setup in the guide needs only Blueprint.

## What it does not do

- No keys, inventory or save files. Your game supplies them and tells the door who may open it.
- Physics doors run on the server, so players on a slow connection may see small corrections.
- Our own tests of packaged multiplayer are not finished, so test your packaged game before you ship.

## Common questions

**How do I make a door open when the player comes near?** Place a door and a Door Automatic Trigger, and point the trigger to the door. [Steps in the guide](https://funbydefault.github.io/door-docs/)

**Can I use my own door mesh?** Yes. Attach the mesh to a hinge, add a Swing Door component and give the hinge the matching component tag.

**Can I try it before I buy?** Yes, the [demo](https://funbydefault.itch.io/door-demo) is free and runs without Unreal Engine.

Which Unreal Engine versions you can download is shown on the Fab page. The plugin was made with the help of AI. This repository holds the guide only.

Support: [funbydefault.dev@gmail.com](mailto:funbydefault.dev@gmail.com)
