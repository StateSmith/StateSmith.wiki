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

