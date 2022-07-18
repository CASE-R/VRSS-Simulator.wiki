This version of the simulator was built specifically to be used by an Oculus Quest 2. Currently as of 13/07/2022 you have to directly build the Unity application via the Unity Editor onto the Quest 2 by loading the project and connecting the Quest 2 to your PC with a link cable. This will require enabling developer mode and is shown below.
> A detailed guide will be added in the future showing how this is done.
<details> 
    <summary><b>How Do I Access Developer Mode?</b></summary>
    <p> Developer Mode can only be accessed once you have booted and paired your headset to the Oculus Mobile App or through the headset itself. If you need help doing this, refer to the <a href="https://developer.oculus.com/documentation/native/android/mobile-device-setup/#enable-developer-mode">Oculus Developer Documentation</a>. The Oculus App requires a Facebook account, so make sure you have access to one although this is expected to change. It might also be a good idea to 'create an organisation' on behalf of King's for future development phases of the project, this was not during project startup.</p>
</details>

Alternatively if you are using an older Oculus device, like an Oculus Rift, you will have to build the simulator for ["Windows, Mac, Linux"](https://github.com/CASE-R/VRSS-Simulator/wiki/Loading-The-VRSS-Simulator#loading-the-vrss-simulator-on-desktop) to be run off your PC and then connect this headset. This was done in the [previous version of the project](https://github.com/CASE-R/VR-SolarSystem-UNITY) for an Oculus Rift device.
> A detailed guide will be added in the future showing how this is done.

<details open>
    <summary><h2>Loading The VRSS Simulator In Oculus Quest 2</h2></summary>
    <p> To build the simulator into the Quest 2, you have to first make sure your Quest device is in developer mode and set up appropriately as hinted at above. Doing this will allow your <code>.apk</code> file to be launched from the App Library from the Quest Home Screen.
    <blockquote> Be sure to look at "Unknown Sources" to launch the simulator as shown below. </blockquote>
    </p>
    <p href="url" align="center">
        <img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/AppLibraryViewExample.jpeg" alt="Screenshot showing example of loading the simulator from 'Unknown Sources' in the App Library" width="512" ></p>
    <p>The project folder uses assets from 2 external resources. As <a href="https://grendelgames.com/setting-up-your-oculus-within-unity-to-develop-vr-applications/#required-applications">shown here in Step 2</a> these are:
    <ul align="center">
      <li>Oculus Integration Plug-In</li>
      <li>XR Plugin Management</li>
    </ul>
    The Oculus Integration assets should already be in the project but if there are potential issues it could be due to missing resources from this package. 
    </p>
    <p>
    The next step is to ensure that Build Configurations are set correctly. If these differ to what is shown in either tutorial, then these should be listed here for reference. <blockquote>VR GameObjects/PreFabs in the Hierarchy are rebuilt from the pre-existing PreFabs provided by Oculus using Valem's YouTube tutorials (see External Resources below) so always edit these PreFabs. They rely on the same scripts but are linked to different models and GameObjects. </blockquote>
    </p>
    <details><summary><b>YouTube Video: How To Build a Unity VR project to the Oculus Quest (and other devices)</b></summary>
    <div align="center">
      <a href="https://youtu.be/pNYY1JsS7tY">
         <img src="https://img.youtube.com/vi/pNYY1JsS7tY/0.jpg" style="width:100%;">
      </a>
</div>
    </details>
    <details><summary><b>External Resources: Overview of Resources + Tutorials</b></summary>
    <p>
    A full list of tutorials and blogs used in the creation of the foundations of the simulator can be found in the old project's <a href="https://github.com/CASE-R/VR-SolarSystem-UNITY#external-resources"> README.md</a>. Click the link to see these, these will also be linked in their respective sections of the Wiki.
    </p>
    </details>
</details>

<details open>
    <summary><h2>Loading The VRSS Simulator On Desktop</h2></summary>
    <p>
    Building the Simulator as a PC app is slightly more straightforward, as this requires you to switch platform in your <code>File > Build Settings</code> from "Android" to "Windows, Mac, Linux". The default Player and Build settings for this are good enough to skip straight into building it in a <b>separate</b> Build folder within the <code>Build(s)</code> folder as the executable produced must have access to the Build assets from within the same folder. This is explained at the end of the above <a href="https://youtu.be/pNYY1JsS7tY">YouTube tutorial</a>.
    </p>
    <p>
    Once your Quest 2 is connected with the Oculus App open <b>and Unknown Sources are enabled</b> via <code>Settings > General > Unknown Sources</code> the executable file from the <code>Build(s)</code> folder can be run.
    Startup of the simulator should instantly recognise active VR input from your headset.
    </p>
</details>