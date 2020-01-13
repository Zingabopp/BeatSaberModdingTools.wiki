The Modding Tools extension adds the following commands to the context menu of the project in Solution Explorer:
* **Set Beat Saber Dir**
  * For projects supporting the *BeatSaberDir* project property, this will generate (or update) a csproj.user file to use your selected Beat Saber path for the project. It will also override the *ReferencePath* project property, so any Beat Saber assembly references not using the *BeatSaberDir* property in their *HintPath* should still work.
![](https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/SetBeatSaberDir_ContextMenu.png)
![](https://raw.githubusercontent.com/wiki/Zingabopp/BeatSaberModdingTools/images/SetBeatSaberDir_DialogNotification.png)