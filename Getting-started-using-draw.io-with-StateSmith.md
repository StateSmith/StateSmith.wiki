You can use draw.io online, the offline app, or even draw.io for confluence. That said, you'll get the best experience using the vscode draw.io extension with the StateSmith plugin. You can now do everything from a single editor! Design your state machine, run the StateSmith code gen, compile and test.

It also (very excitedly) opens the door for us to add features I thought would take a long time to get to. Things like a state machine simulator or even live visual tracing of a state machine running on embedded hardware.

![image](https://user-images.githubusercontent.com/274012/218110836-61a19871-9b07-48fa-81f5-bf21569dea69.png)

# Plugin
`draw.io` is amazing, but currently lacks functionality for nested/hierarchical state machine designs. You might not care if you are working with a relatively flat state machine.

The [StateSmith-drawio-plugin](https://github.com/StateSmith/StateSmith-drawio-plugin) adds helpful functionality and also some ready made states and state machines.

Can't use the plugin? Using `draw.io` for confluence? See section near bottom. The core StateSmith library that reads `draw.io` files does not require use of the plugin. It's just handy.

Also see this [discussion](https://github.com/StateSmith/StateSmith/issues/111) regarding using UML 2.5 shapes.

---

# Requirements
## Installation instructions
Meet the basic StateSmith [install requirements](https://github.com/StateSmith/StateSmith/wiki/StateSmith-install-requirements)

## Use StateSmith v0.7.3 (or newer)
StateSmith v0.7.3 added support for draw.io files: https://github.com/StateSmith/StateSmith/blob/v0.7.3-alpha/CHANGELOG.md#073-alpha

## Install draw.io extension for vscode
https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio

This isn't technically required, but it makes life easy and it is pretty excellent! See later sections on how to use the plugin with the draw.io website and offline application.

---

# Quick start
Download the [StateSmith draw.io example](https://github.com/StateSmith/example-drawio-1/archive/refs/heads/main.zip), extract and open vscode in the directory.

Open the `src/Tutorial1Sm.drawio.svg` file, the `vscode-drawio` extension will ask you if you want to load the `StateSmith-drawio-plugin`:

![image](https://user-images.githubusercontent.com/274012/213775961-15cce0b8-f6db-4a68-98b4-2dec53bc3b2c.png)

Click `Allow` if you trust it. I do :)

You should only have to do this once. The `vscode-drawio` extension will remember your choice. You will, however, get another prompt if you alter the plugin .js file or select a different plugin.

---

## Using the `StateSmith-drawio-plugin` plugin

The left sidebar should show StateSmith shapes. You can drag these onto your drawing or click them to insert.

![image](https://user-images.githubusercontent.com/274012/213781590-ba712035-2f98-44cd-bc70-0d480cb6451e.png)

You don't have to use these shapes for StateSmith to work with draw.io files, but they are pretty handy.

### Restrictions on styling ⚠
You can style the draw.io shapes however you want. StateSmith doesn't care **EXCEPT** for text nodes like below that set the parent node's event handlers. Those text nodes must have have matching style elements (in any order): `fillColor=none;gradientColor=none;strokeColor=none;resizable=0;movable=0;deletable=0;rotatable=0;`. You can safely change their font family, size and stuff.

![inner-text-node-styling](https://user-images.githubusercontent.com/274012/213781430-60e8d8d1-54c1-490f-b603-be1484c36b7c.gif)

3 buttons are added to the top toolbar as well. They help enter and exit groups:

![image](https://user-images.githubusercontent.com/274012/213781708-e47e178c-c57f-48f2-8df8-c4f23701bbf7.png)

---

# Manual setup

If you are doing the quick start, you can skip this section. This section describes what you need to do for a general vscode project.

Download the StateSmith plugin file you want to use from https://github.com/StateSmith/StateSmith-drawio-plugin/releases

Look under assets and select the `StateSmith-drawio-plugin-<version>.js` file.

<details>
  <summary>Click here to see gif</summary>

![getting-the-asset](https://user-images.githubusercontent.com/274012/213780866-75251669-7da1-4905-96f4-a569ff578fca.gif)

</details>

Move the .js file to your vscode project dir (or somewhere else if you adjust the below path to match).

Enable the StateSmith plugin by editing `.vscode/settings.json`
```json
{
    "hediet.vscode-drawio.plugins": [
        {"file": "${workspaceFolder}/StateSmith-drawio-plugin-<your-version-here>.js"}
    ]
}
```

---

# Using plugin with draw.io online https://app.diagrams.net/
You can copy the contents of `StateSmith-drawio-plugin-<version>.js` and paste directly into your browsers developer console to load the plugin.

![use-online](https://user-images.githubusercontent.com/274012/213779641-c44d43ec-3490-4b53-ad29-08bf86f2c28b.gif)

If there's enough interest, we can also create a [tampermonkey script](https://www.tampermonkey.net/) so that the injection is automatic.

# Using plugin with draw.io offline application
You can copy the contents of `StateSmith-drawio-plugin-<version>.js` and paste directly into the applications developer tools console (see above).

![image](https://user-images.githubusercontent.com/274012/213777867-0f7f42fa-aa71-42d6-bbe7-84f141320eab.png)

It would be nice if we could integrate more officially with the application. Want to help? See issue: https://github.com/StateSmith/StateSmith-drawio-plugin/issues/5

---

# Using draw.io without the plugin
The core StateSmith library that reads `draw.io` files does not require use of the plugin. It's just handy.

Here's a [template](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=StateSmith%20Template.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1yLK0es2Jf9LB6FRSt3loK6Pkxe8vlxo0%26export%3Ddownload) with some shapes you can use if you like. You don't have to use these shapes though.

You can use your own custom shapes as long as the shape labels match what StateSmith expects. See above for notes about restrictions on styling.
