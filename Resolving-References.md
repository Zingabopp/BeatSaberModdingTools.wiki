After creating the project, there are some initial tasks you need to do before you start coding. You'll notice that you have some errors and your project won't build. These errors are telling you that your project doesn't know where to find the game assemblies.

<img src="https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/GettingStarted/GettingStarted_04.png" width="800">

---
* To fix the errors, right-click your project in the `Solution Explorer` -> `Beat Saber Modding Tools` -> `Set Beat Saber Directory`
  * **Important:** If this is your first time using Beat Saber Modding Tools (or you updated Visual Studio), make sure you set your game directory in the settings. [Instructions](https://github.com/Zingabopp/BeatSaberModdingTools/wiki/Extension-Settings)
  * If the project doesn't use `BeatSaberDir` (or isn't correctly set up), you may have to use `Add Reference Paths` as well.
  * If the `Beat Saber Modding Tools` menu doesn't show up, it usually means the extension hasn't loaded yet. You can either wait or force it to load by going to `Extensions` -> `Beat Saber Modding Tools` -> `Settings...` and closing the dialog.

<img src="https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/GettingStarted/GettingStarted_05.png" width="800">

---
* You should see a message box confirming your `BeatSaberDir` project property was set to the location of your Beat Saber install.
  * If you received an error that you you don't have a Beat Saber install path chosen. Set the location of your Beat Saber install by following the instructions on the [Extension Settings](https://github.com/Zingabopp/BeatSaberModdingTools/wiki/Extension-Settings) page.

<img src="https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/GettingStarted/GettingStarted_06.png" width="800">

---
* Sometimes after the `BeatSaberDir` is set your references will still have yellow symbols on them. Usually they'll go away if you expand the `References` tree and click around on it. Otherwise, you can just unload/reload the project.

<img src="https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/GettingStarted/GettingStarted_07.png" width="800">

---
* Once the errors go away, your mod should build and work in Beat Saber.

<img src="https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/GettingStarted/GettingStarted_08.png" width="800">

[Creating the Project](https://github.com/Zingabopp/BeatSaberModdingTools/wiki/Creating-the-Project) | [Adding References](https://github.com/Zingabopp/BeatSaberModdingTools/wiki/Adding-References)