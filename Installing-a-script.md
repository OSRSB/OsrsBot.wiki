This page is likely to change dramatically in the future, but the scripts themselves should remain universally compatible regardless of the manner of creation.

Currently scripts are a hectic mess to create and install. Currently the only manner is to remove the package declaration from the file you make in testsScripts and then open file explorer (if windows) and head into the intellij directory and find the class file with whatever name you gave the .java file followed by .class. Copy that file and move it into the GService\Scripts\Precompiled directory and you will now have a functional script to test.

Because of this I would currently recommend running the bot in mixed-mode (--bot-runelite) and creating your script in RuneLiteTestFeatures in \rsb\botLauncher and then when you're finished creating moving the code into the Test.class in testsScripts or whatever class you decide to name that and following the above instructions.

This will **DEFINITELY** be changed in the very soon future, but for now this is the only manner to install a script.