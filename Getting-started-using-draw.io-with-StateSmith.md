
# Intro
draw.io is amazing, but currently lacks features that are helpful for nested/hierarchical state machine designs.

The `StateSmith-drawio-plugin` adds the missing features and also some ready made shapes. You can use draw.io without the plugin (will document more later).

# Requirements
## Installation instructions
See https://github.com/StateSmith/StateSmith/wiki/StateSmith-install-requirements

## Use StateSmith v0.7.3 or later
StateSmith v0.7.3 or later is when support for this plugin was added. https://github.com/StateSmith/StateSmith/blob/v0.7.3-alpha/CHANGELOG.md#073-alpha

## Install draw.io extension for vscode
https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio

This isn't technically required, but it makes life easy and it is pretty excellent! See further down on how to use the plugin with the draw.io website and offline application.


# Quick start
Download StateSmith project from TODO, extract and open vscode in `examples\_other\Tutorial1-drawio-blank` directory.

Open the `src/Tutorial1Sm.drawio.svg` file, the `vscode-drawio` extension will ask you if you want to load the `StateSmith-drawio-plugin`:

![image](https://user-images.githubusercontent.com/274012/213775961-15cce0b8-f6db-4a68-98b4-2dec53bc3b2c.png)

Click `Allow` if you trust it. I do :)

You should only have to do this once. The `vscode-drawio` extension will remember your choice. You will, however, get another prompt if you alter the plugin .js file or select a different plugin.

---

## Using the `StateSmith-drawio-plugin` plugin

The left sidebar should show StateSmith shapes. You can drag these onto your drawing or click them to insert.

![image](https://user-images.githubusercontent.com/274012/213781590-ba712035-2f98-44cd-bc70-0d480cb6451e.png)

Note: you don't have to use these shapes for StateSmith to work with draw.io files, but they are pretty handy.

Note: you can style these shapes however you want. StateSmith doesn't care **EXCEPT** for text nodes like below that set the parent node's event handlers. Those text nodes must have have matching style elements (in any order): `fillColor=none;gradientColor=none;strokeColor=none;resizable=0;movable=0;deletable=0;rotatable=0;`. You can safely change their font family, size and stuff.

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

Enable the StateSmith plugin by editing [.vscode/settings.json:](https://github.com/StateSmith/StateSmith/blob/63090d992be5be33abf1086d57664be0999421fd/examples/Tutorial1-complete/.vscode/settings.json)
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

# Using plugin with draw.io offline application
You can copy the contents of `StateSmith-drawio-plugin-<version>.js` and paste directly into the applications developer tools console (see above).

![image](https://user-images.githubusercontent.com/274012/213777867-0f7f42fa-aa71-42d6-bbe7-84f141320eab.png)




