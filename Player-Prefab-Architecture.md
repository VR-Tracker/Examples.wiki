# Presentation

VR Tracker Player prefab architecture is simple, here is an example :

![](https://static.notion-static.com/3335efe0-98f4-41e8-9f29-8211a29e6fa2/Capture_decran_2018-01-04_a_22.17.53.png)

# **VR** **Tracker Player**

The parent, the **VR** **Tracker Player** prefab itself contains the Player Network Identity, with local player authority, allowing it to be networked on the other players for multiplayer applications.

The **Network Transform** is necessary for the **Network Transform Child** .

The **Network Transform Child ** allows to Network child object movements. In our case we usually want to network the childrens of **VR Tracker Player** , which are often Tag (player headset or player controller). The **Target** are set to both children as you can see in the screenshot below :

![](https://static.notion-static.com/69dfb045-7385-4180-bf66-2ac2fcd6da59/Capture_decran_2018-01-04_a_22.40.57.png)

 **VR Tracker Pickup ** script can seem to be not at a good place here as it is simply used to grab, drag and drop objects using the Wand (a Tag with a button). But we have to set it here because is has Networked functions and Unity requires those functions to be where the **Network Idendity** script is. 

The **Tag Pickup** is the Gameobject containing the **VR Tracker Tag ** script used for the Wand (here **VR Tracker Wand** )

The **Collision Detector** is the Gameobject containing the **Collider** that will detect collision with the object to move. In a later version we could use a raycast. In this case it's the **Input** object in **VR Tracker Wand** . That object needs to have the script **Collision Detector.** 

# VR Tracker Headset

VR Tracker Headset represents the user VR headset, it has a camera as children, and also the user body.

![](https://static.notion-static.com/5d0779a7-ce43-4e76-b074-9e5532d504a3/Capture_decran_2018-01-04_a_22.34.33.png)

 **VR Tracker Tag** is of course the script receive the Tag position and will set those positions to this transform.

![](https://static.notion-static.com/c8f10e01-f943-4b29-91b7-97bfda2a5988/Capture_decran_2018-01-04_a_22.23.41.png)

 **Enable On Load** script enables the Camera only for the Local player. This is important for multiplayer games.

# VR Tracker Wand

 **VR Tracker Wand** is a controller made of a Tag and a button.

![](https://static.notion-static.com/ffb8427d-e1f9-4d56-b782-e955973425ac/Capture_decran_2018-01-04_a_22.50.20.png)

VR Tracker Wand contains simply a **VR Tracker Tag ** script, with the Orientation Enabled.

![](https://static.notion-static.com/d5be4729-cc11-424f-b242-3e9089a03efb/Capture_decran_2018-01-04_a_22.50.46.png)

The **wand_3D_model** is just the 3D model (mesh) representing the controller

The **Input** Gameobject is for interactions, it contains the **Collider** , in conjunction with the **Rigibody** and **Collision Detector** to detect collision with other object we want to select.

 **NOTE** : The collider **MUST** have **isTrigger** set.

![](https://static.notion-static.com/87715067-ce04-487f-894c-9efa1c82e249/Capture_decran_2018-01-04_a_22.50.56.png)

 **VR Input** is from VR Standard Assets and is made to interact with selectors and other object, it is used in the Intro Assignation Scene for example to select the buttons. The selectable objects must have **VR Interactive Item** scripts.

 **VR Tracker Raycaster** uses Ray casting from **Input** to interact with the **VR Interactive Item** . It can be used to select object at a certain distance. This is the script that draws the blue line from the Wand in scene mode, but we could also add a line the User could see, that would start when pushing the Wand button.

![](https://static.notion-static.com/4a42339d-abce-41f8-93a4-f988e602882b/Capture_decran_2018-01-04_a_23.40.11.png)

Learn more about VR interactions in Unity here :

[Unity - Interaction in VR](https://unity3d.com/fr/learn/tutorials/topics/virtual-reality/interaction-vr)