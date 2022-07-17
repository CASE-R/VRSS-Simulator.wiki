This version of the simulator was built specifically to be used by an Oculus Quest 2. Currently as of 13/07/2022 you have to directly build the Unity application via the Unity Editor onto the Quest 2 by loading the project and connecting the Quest 2 to your PC via the link cable. This will require developer mode, this is shown in this [Grendel Games Blog](https://grendelgames.com/setting-up-your-oculus-within-unity-to-develop-vr-applications/), giving a full walkthrough of what should be done.
> A detailed guide will be added in the future showing how this is done.

Alternatively, if you are using an older Oculus device it may be possible to use a similar method above but building the simulator for "Windows, Mac, Linux" to be run off your PC and then used through a connected headset (this was done in the [previous version of the project](https://github.com/CASE-R/VR-SolarSystem-UNITY) for an Oculus Rift device).
> A detailed guide will be added in the future showing how this is done.

<details open>
    <summary><h2>Loading The VRSS Simulator In Oculus Quest 2</h2></summary>
    <p>
    To load up the simulator within the Quest 2 during testing, you have to first make sure your Quest device is in developer mode and set up appropriately as hinted at above.
    Doing this will allow your `.apk` file to be launched from the App Library from the Quest Home Screen.
    <blockquote> Be sure to look at "Unkown Sources" to launch the simulator as shown below. </blockquote>
    <p>
    <p href="url" align="center">
        <img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/AppLibraryViewExample.jpeg" alt="Screenshot showing example of loading the simulator from 'Unknown Sources' in the App Library" width="512" >
    </p>
</details>

<details open>
    <summary><h2>Loading The VRSS Simulator On Desktop</h2></summary>
    <p>
    Assuming you have built the simulator as a desktop app from the Unity Engine, once your Quest 2 is connected with the Oculus App open <b>and Unknown Sources are enabled</b> via <code>Settings > General > Unkown Sources</code> the executable file from the <code>Build(s)</code> folder can be run simply as that.
    Startup of the simulator should instantly recognise active VR input from your headset.
    </p>
</details>