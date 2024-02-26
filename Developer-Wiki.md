Below are the notes on the behind the development of VR Lab
# Asset Packages
The following section shows the asset packages that were used in this project:
## [Chemistry Lab Items Pack](https://assetstore.unity.com/packages/3d/environments/chemistry-lab-items-pack-220212)
This asset provided the project with the majority of the glassware, as well as providing a lab scene.

## [XR Interaction Toolkit](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/index.html)
The XR Interaction Toolkit provided the project with the basis of VR interactions. This projects uses the existing XR Rig from this toolkit. All objects that are interactable use the Grab Interactable.cs script.

## [Clipboard](https://assetstore.unity.com/packages/3d/props/clipboard-137662#description)
The clipboard was gathered from the Unity Asset store and was created by cookiepopworks. This allows us to have a aesthetically pleasing clipboard without having to rebuild the wheel.

## [OpenAI Unity](https://openupm.com/packages/com.openai.unity/)
The OpenAI Unity package allows us to contact OpenAI API to get generated items, including text, speech, and imagery. Our AI assistant is built off of this package, with modifications made to the original code.

# Main Menu
The main menu is where the project starts. To go anywhere else, you will have to traverse through here.
##Load
The load button will show a variety of labs that are accessible to the user. When a lab is selected, the user will be transported to that lab.

# Pause Menu
The pause menu was created by adding buttons to a panel within the PauseMenu under PauseUI in the XR rig's main camera section. The scripts it utilizes are: Disappear, PauseInteractions, and PressA.
* Disappear activates upon the Lab being loaded in and hides the pause menu from view.
* PauseInteractions manages the pressing of buttons and their outcomes.
* PressA required the binding of the right controller's primary button in the XR input action references. It calls the Pause Menu up at the press of the 'A' button.

#Tutorial Lab
The tutorial lab is a basis for users to come and see how the system will work. Any information that the user needs to know should be put into this room and explained to them, otherwise confusion may arise.

# Lab

# Gaze Interaction
**To be implemented**

Research regarding displaying item descriptions within the game will be implemented through the gaze feature (See [Tools](https://github.com/reberaidan/VRLab/wiki/Tools)). Main source of information is gathered from [tomazsaraiva](https://github.com/tomazsaraiva/unity-gaze-interaction/releases/tag/v1.0.1).

# AI Assistant
The use of AI in this project is paramount to this project. The following documentation shows modifications made to the original code and steps through how it is used.
