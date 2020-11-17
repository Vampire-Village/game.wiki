We are using [ParrelSync](https://github.com/VeriorPies/ParrelSync) to test multiplayer locally. With ParrelSync, you can clone the project multiple times and sync the clones with the main project. This saves time as we don't have to build the project first to test for multiplayer, or require other people to be online!

# Fixing Missing ParrelSync Package

When you first downloaded the project, you might encounter an error in your Unity's Console window about missing ParrelSync package. Here is how to fix it:

1. Download [Git](https://git-scm.com/downloads) if you don't have it yet. (Note: This is something different than GitHub Desktop)
2. Open the Unity project.
3. Open the Package Manager window (`Window > Package Manager`).
4. Click the `+` button on top left of the Package Manager window and click `Add package from git URL...`.

![](https://github.com/VeriorPies/ParrelSync/raw/master/Images/UPM_1.png?raw=true)

5. On the text box that popped up, paste `https://github.com/VeriorPies/ParrelSync.git?path=/ParrelSync` and then click `Add`.

![](https://github.com/VeriorPies/ParrelSync/raw/master/Images/UPM_2.png?raw=true)

6. Make sure that ParrelSync is on the package list and you're all set!