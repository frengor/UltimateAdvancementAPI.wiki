* [Before starting](./Before-starting)
* How to use
	* [Step 1 | Configure the Advancements](./Step-1-|-Configure-the-Advancements)
	* [Step 2 | Configure the Java project](./Step-2-|-Configure-the-Java-project)
***

### Before starting

This tool was created with the aim of facilitating the creation of advancements, totally avoiding coding the graphic part of making advancements.

It is still in beta. Please report bugs [on GitHub](https://github.com/frengor/UltimateAdvancementAPI/issues).
Currently the site does not save data on the cloud, so exiting the browser is equivalent to losing all the progresses you've made so far!

With this tool you can:
* Create advancement tabs using a graphical tool
* Generate the classes for your advancements

Link to [UltimateAdvancementAPI](https://frengor.com/UltimateAdvancementAPI/generator/).

### Step 1 | Configure the Advancements

Using the tool is really simple, there is an advancement GUI and at first there is only a newly `AdvancementTab` created and its` RootAdvancement`.

In order to add a new `AdvancementTab` press the `+` at the top of the Advancement GUI. Instead, press the green `+` at the side of any `Advancement` to add a new child to it.

Anything visible can be configured and the properties related to the `AdvancementTab` are:

| Field | Description |
|:---:|:---:|
| Namespace | The unique name of the `AdvancementTab` |
| Background |  The background of the `AdvancementTab` |

The properties related to the `Advancement` are most the same of `[AdvancementDisplay](https://github.com/frengor/UltimateAdvancementAPI/wiki/AdvancementDisplay)`, the differences are:

| Field | Description | Values|
|:---:|:---:|:---:|
| Visibility | The visibility of the `Advancement`. You can choose between the [Built-in Visibilities](https://github.com/frengor/UltimateAdvancementAPI/wiki/Advancement-Visibility-System#built-in-visibilities)| `None`, `Vanilla`, `Parent Granted`, `Hidden` |
| IsFancy |  See what this field changes [here](https://github.com/frengor/UltimateAdvancementAPI/wiki/AdvancementDisplay#advancementdisplay-vs-fancyadvancementdisplay)   | - |
| Advancement Type |  What type of `Advancement`. Changing    | `[RootAdvancement](https://github.com/frengor/UltimateAdvancementAPI/wiki/Advancements#rootadvancement)`, `[BaseAdvancement](https://github.com/frengor/UltimateAdvancementAPI/wiki/Advancements#baseadvancement)`, `[MultiParent](https://github.com/frengor/UltimateAdvancementAPI/wiki/Multi-Parents)`, `[MultiTask](https://github.com/frengor/UltimateAdvancementAPI/wiki/Multi-Tasks)`, `[FakeAdvancement](https://github.com/frengor/UltimateAdvancementAPI/wiki/FakeAdvancement)`|
| Advancement Parent |  The parent of the `Advancement`   | The [AdvancementKey](https://github.com/frengor/UltimateAdvancementAPI/wiki/Advancements#advancement) of the parent|

Below put the package of your Java project.

### Step 2 | Configure the Java project

* Create a new project on you IDE and make a new package.
* Make your own main class of the plugin.
* Set the package below the `UltimateAdvancementGenerator` page (the package can be the same of your own main class) and click `Download Java Code`.

The downloaded ZIP file will contains:
* The `advs` folder. Inside there are:
	* Sub-package of every `AdvancementTab` with all the classes of the generated advancements.
	* AdvancementTabNamespaces class that contains a namespace of every `AdvancementTab`.
* A file called `initTabs.java`. This isn't a class, it contains:
	* UltimateAdvancementAPI intance.
	* `AdvancementTab` instances.
	* `#initializeTabs()` method that initialize every tab.
	
Miss the event that will show the `AdvancementTab`s.

* Open your project folder and go to the right package and drag in it the `advs` folder.
* In your main class copy and paste the content of `initTabs.java`.
* Check that everything is ok and generate your plugin!
