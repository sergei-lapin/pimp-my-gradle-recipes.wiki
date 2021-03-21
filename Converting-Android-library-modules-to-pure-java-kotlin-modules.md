So, what if I tell you that it's possible to convert your android library modules to pure java/kotlin modules in case if there's no android resources in them?  
What benefit one will gain from that you might ask?  
You'll get **less tasks**, **smaller artifact output**, **simpler builscript configuration** and total **reduce of your build times**.  
All of it is possible thanks to [Stepan Goncharov](https://github.com/stepango) and his plugins [androidJar](https://github.com/stepango/android-jar) and [aar2jar](https://github.com/stepango/aar2jar).  
Please refer to [this](https://github.com/sergei-lapin/pimp-my-gradle-recipes/tree/master/pureKotlinAndroidModules) simple example that I have set up for you in order to clarify on how to set up this approach in your project.
