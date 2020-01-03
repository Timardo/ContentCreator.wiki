If you ever had any experience with creating a mod, this one will be easy for you.
First of all, you have to know what Forge version are you going to create the addon for. Yes, it's important, thanks to Forge's obfuscation system.

1. Follow [this preparation tutorial](https://mcforge.readthedocs.io/en/latest/gettingstarted/)
2. Add ContentCreator as dependency. The easiest way of doing so is putting compiled mod into new folder in project root, let's name the folder `libs`.
Copy the right version of ContentCreator jar file here and add following line to the `build.gradle` file under the dependencies category: `provided files('libs/<the_name_of_the_jar>.jar')`. You can add more dependencies if you want to interact with other mods, just do the same for them - put their compiled jar files into `libs` folder and add another line to the `build.gradle` file
3. Create main class, let's call it `MyAwesomeAddon` and put in some package eg. `my.addon`. The main class must implement the `IContentAddon` interface form ContentCreator. You will have to implement 5 methods which are pretty self-explaining
 - a) `load` - this method gets called when loading the addon. Do all the preparations and registrations here, the ICommandSender parameter holds the sender of load command, this one can be null if the addon is being loaded by external code. ContentLoaderManager is used to register commands and events, more [here](Registering-events-and-commands)
 - b) `unload` - currently not implemented, but this one will get called when unloading the addon. Clean up everything that needs to be, except unregistering events and commands, that is done automatically
 - c) `getName` - add the name of your addon as return value
 - d) `getVersion` - add the version of your addon as return value. Even though I don't care what versioning system you use, **please** include the Minecraft version here
 - e) `getAddonID` - add unique name for your addon as return value, should contain only letters a-z no uppercase, no underscores or dashes, just plain latin lowercase alphabet
4. Next you will have to define the main class for ContentCreator to load. Create and empty file in `src/resources` folder and name it `main.cl`. That `.cl` is an extension of the file and is important. Open it in text editor of your choice and put the full name of your main class on the first line, in this example it would be `my.addon.MyAwesomeAddon`
5. That's it, you have your first addon written, it does nothing, but is really powerful, check [this page](Registering-events-and-commands) for info how to register events and commands correctly
6. Also it's quite important to build the addon. Just open shell of your choice in project folder and execute `gradlew build` command. Compiled output can be found in `build/libs` folder. The one without sources in name if you haven't commented out `makeObfSourceJar = false` in `build.gradle` file under `minecraft` category (recommended)

If you are not sure how exactly should an addon look like, I created an example [here](https://github.com/Timardo/SampleCCProject).