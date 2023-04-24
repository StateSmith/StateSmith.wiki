StateSmith recognizes the following file extensions as draw.io files:
* `.drawio.svg` (encoded xml)
* `.drawio` (regular xml)
* `.dio` (regular xml)

Which to choose?

## `.drawio`/`.dio` (regular XML)
This is a regular XML file. Need to open with draw.io to see graphical design.

Pros:
* draw.io offline app opens this type automatically (just double click).
* vscode draw.io extension recognizes this type automatically.
* Can see changes in design XML with git.

Cons:
* Not an image that can be viewed without draw.io. Can be exported as SVG or PNG though.
* Can be less useful for pull requests (depending on platform).

## `.drawio.svg` (encoded XML)
This is a Scalable Vector Graphics (SVG) image file. It is still editable by draw.io because the draw.io XML is encoded inside it.

Pros:
* Design file is a valid SVG image that can be used in markdown and other files!
* Can be really great for pull requests as you can see image differences.
* vscode drawio extension recognizes this type automatically.

Cons:
* The design is encoded inside the SVG file. Might want to treat as a binary file for git.
* A bit harder to [see XML](https://drawio-app.com/blog/extracting-the-xml-from-mxfiles/).

## Converting between types
The file choice isn't too important as you can easily switch between them. Pick one and try it.

