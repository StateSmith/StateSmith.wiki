You can style the draw.io shapes however you want. StateSmith doesn't care **EXCEPT** for text nodes like below that specify the parent node's handlers. Those text nodes must have have matching style elements (in any order): `fillColor=none;gradientColor=none;strokeColor=none;resizable=0;movable=0;deletable=0;rotatable=0;`. You can safely change their font family, text color, size and stuff though.

This is required so that StateSmith knows how to parse those nodes.

![inner-text-node-styling](https://user-images.githubusercontent.com/274012/213781430-60e8d8d1-54c1-490f-b603-be1484c36b7c.gif)

Related: https://github.com/StateSmith/StateSmith/issues/111