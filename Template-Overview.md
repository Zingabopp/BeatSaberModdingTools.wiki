All templates share the following features:
* The project will build as long as the Beat Saber references can be resolved (Either by setting *BeatSaberDir* or adding the *Reference Paths* to the project properties).
* **BuildTargets.targets** file that contains a collection of MSBuild *Targets* and *Tasks*. This file is self-contained and can be added to (probably) any Beat Saber mod project as long as `<Import Project="BuildTargets.targets" />` is added to the csproj or csproj.user file.
  * Targets:
    * **CopyToPlugins**: Copies the built assembly .dll and portable .pdb debug file to `(*BeatSaberDir*)\IPA\Pending\Plugins`. The mod will be loaded the next time the game is started.
      * If Beat Saber is run with the launch option **--debug**, logged Exception StackTraces will include file and line numbers.
    * **ZipRelease**: When the *Release* build configuration is selected, the mod will be zipped inside `bin\Release\zip` with a filename in the form of `<AssemblyName>-<AssemblyVersion>-<BeatSaberGameVersion>-<GitShortCommitHash>.zip` (i.e. `MyNewBeatSaberMod-0.0.1-bs1.6.2-361db64.zip`).
      * This zip file has the assembly inside the Plugins folder and is ready to upload to BeatMods.
      * AssemblyVersion and BeatSaberGameVersion are read from the manifest.json.
      * This build target will also check to make sure the mod version specified in the manifest.json matches the AssemblyVersion in AssemblyInfo.cs. If they don't match, a build error will be shown in the *Error List*.