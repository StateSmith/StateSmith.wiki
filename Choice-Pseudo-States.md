StateSmith now supports Choice Pseudo States / Choice Points with `else`.

Choice points are not states. They can only be passed through during a transition.
This requires that they always have a default transition which is usually specified as `else`, but
it could also just be a default true transition with a higher order. In fact, `else` is just converted to a very large order number (see `Behavior.ELSE_ORDER`).

![image](https://user-images.githubusercontent.com/274012/218221391-ef332a88-cc4a-4b1c-ac19-98a062cbad49.png)

A choice diagram node can have any shape as long its text matches either `$choice` or `$choice : some_label`. StateSmith also supports [PlantUML choice states](https://plantuml.com/state-diagram#8bd6f7be727fb20e).

Choice point labels are optional and do not have to be unique.

You can choose to hide a `$choice` label.

https://github.com/StateSmith/StateSmith/issues/40
