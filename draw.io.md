You can use draw.io online, the offline app, or even draw.io for confluence. That said, you'll get the best experience using the vscode draw.io extension with the StateSmith plugin. You can now do everything from a single editor! Design your state machine, run the StateSmith code gen, compile and test.

It also (very excitedly) opens the door for us to add features I thought would take a long time to get to. Things like a state machine simulator or even live visual tracing of a state machine running on embedded hardware.

![image](https://user-images.githubusercontent.com/274012/218110836-61a19871-9b07-48fa-81f5-bf21569dea69.png)

Also see this [discussion](https://github.com/StateSmith/StateSmith/issues/111) regarding using UML 2.5 shapes.

---

# Requires StateSmith v0.7.3+
StateSmith [v0.7.3](https://github.com/StateSmith/StateSmith/blob/v0.7.3-alpha/CHANGELOG.md#073-alpha) added support for draw.io files.

---

# Quick start
[Tutorial 2](https://github.com/StateSmith/tutorial-2) walks you through how to use the plugin.

---

# File Choice
StateSmith recognizes the following file extensions as draw.io files:
* `.drawio.svg` (encoded xml)
* `.drawio` (regular xml)
* `.dio` (regular xml)

Which to choose?

## `.svg` (encoded XML)
Pros:
* design file is a valid svg image that can be used in markdown and other files!
* can be really great for pull requests as you can see image differences.
* vscode drawio extension recognizes this type automatically.

Cons:
* the design is encoded inside the svg file. This makes it harder to see changes in git.
* a bit harder to [see XML](https://drawio-app.com/blog/extracting-the-xml-from-mxfiles/).

## `.drawio`/`.dio` (regular XML)
Pros:
* easier to see changes in git.
* draw.io offline app opens this type automatically.
* vscode drawio extension recognizes this type automatically.

Cons:
* not an image that can be embedded/shared easily.
* can be less useful for pull requests (depending on platform).

## Converting between types
The file choice isn't too important as you can easily switch between them. Pick one and try it.

---

# [StateSmith-drawio-plugin](https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/)
The core StateSmith library that reads draw.io files does not require use of this plugin. It's just really handy.

https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/

---

# Using draw.io without the plugin
Here's a [template](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=StateSmith%20Template.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1yLK0es2Jf9LB6FRSt3loK6Pkxe8vlxo0%26export%3Ddownload) with some shapes you can use if you like. You don't have to use these shapes though.

You can use your own custom shapes as long as the shape labels match what StateSmith expects. See [restrictions on styling](https://github.com/StateSmith/StateSmith/wiki/draw.io:-styling-restrictions).

Also see this [discussion](https://github.com/StateSmith/StateSmith/issues/111) regarding using UML 2.5 shapes.

---

# Restrictions on styling ⚠
You can style the draw.io shapes however you want. StateSmith doesn't care **EXCEPT** for some [special text nodes](https://github.com/StateSmith/StateSmith/wiki/draw.io:-styling-restrictions).
