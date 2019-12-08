Welcome to the godot_oculus_quest_toolkit wiki!

# Tutorials
ToDo :-)

# Features
Functionality for the main ARVR nodes is provided via `Features` that can be attached via drag and drop to the correct parent. Features often provide several settings in the Inspector to be configured. You find a feature in the subfolder with the name of the expected parent node.


# Getting Started
## Running the included demos
For convenience this repository includes already prebuild versions of the 
godot oculus mobile plugin ([Godot Oculus Mobile](https://github.com/GodotVR/godot_oculus_mobile))
and  an android debug package. The included demo scene is directly exportable without
any modifications needed.
You need to use a recent build of Godot 3.2 (at the time of writing https://godotengine.org/article/dev-snapshot-godot-3-2-beta-3). Prebuild dev snapshot versions can be also downloaded form [https://hugo.pro/projects/godot-builds/](https://hugo.pro/projects/godot-builds/).
You then need to have adb and jarsigner setup inside Godot->Editor->Editor Settings->Export->Android ([details can be found here](https://docs.godotengine.org/en/latest/getting_started/workflow/export/exporting_for_android.html)), connect your Quest to your PC and press the deploy button:

![deploy](https://raw.githubusercontent.com/NeoSpark314/godot_oculus_quest_toolkit/master/doc/images/godot_deploy_to_android.jpg)

## A note about performance
The Oculus Quest uses a mobile chip for rendering, has a high resolution display and needs to render the scene for each eye.
It is thus severely limited in it's computational power. Performance if of utmost importance for VR and having a stable framerate is essential!

I would **strongly** suggest to **always** use a tool like the [OVR Metrics Tool](https://developer.oculus.com/documentation/quest/latest/concepts/mobile-ovrmetricstool/) and check the current framerate (and other stats) during development. This is how the OVR Metrics tool looks inside the Quest when running:

![ovr_metrics](https://raw.githubusercontent.com/NeoSpark314/godot_oculus_quest_toolkit/master/doc/images/ovr_metrics_tool.jpg)

Even a minor change (like a transparent UI element) might heavily impact the performance and result in an unplayable application/game. These things are hard to find after several changes occurred and extremely time consuming to track down. 

Two talks on YouTube from OC5 that provide a good introduction to performance on Quest are [Porting Your App to Oculus Quest](https://www.youtube.com/watch?v=JvMQUz0g_Tk) and [Reinforcing Mobile Performance with RenderDoc](https://www.youtube.com/watch?v=CQxkE_56xMU).
