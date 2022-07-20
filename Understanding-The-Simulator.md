# Non-Technical Overview
The foundations of the simulator can be broken down into 4 main blocks:
1. **Units & Scaling** > This takes into consideration how celestial objects and the physics being applied are rescaled appropriately for the simulated model.
2. **Physics** > This looks into what is needed to correctly model physics and how to implement it taking into consideration Units & Scaling.
3. **Building The Scene** > This involves assembling GameObjects, PreFabs and other assets to construct the scene in the Unity Engine that is to be simulated.
4. **User Experience** > This details what was done to give the user control of the simulation whilst in a VR environment e.g. constructing UI and tools.

Once these are in place, they can be added to to evolve the simulator into a multi-featured tool to demonstrate gravity between masses.
> [CASE-R's](https://github.com/CASE-R) BSc report for the original project is also linked later for additional information if needed. It can also be [found here](https://qaiser-khan.notion.site/qaiser-khan/Home-611037534bcd40069d14fcf72ea6057c?v=7b9ff0510b974be59373a3bda82215ea&p=756ccf120db34ddc9abc63066cbdf8b7).

# Units & Scaling
Just like normal unit systems, building this simulator required definition of a new unit system that was comparable to Astronomical Units (AU) and the SI Unit system. One reason for this is due to the [6-9 digit precision of float variable](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types), which are used throughout most script components like in the `Rigidbody` component used in Celestial PreFabs. Another is that the AU system reduces the very large values in the SI system by too much, and so we have to reduce this scaling factor so that the Unity Engine can use reasonable float values when calculating something with length or mass for example. Thus, the most reasonable unit definitions would best be based off a variation of the AU system where mass is measured in Earth Masses (M), length is measured in Astronomical Units (AU), and time is measured in Mean Solar Days (D) which approximates to 24 hours. 

<div class="tg-wrap" align="center"><table>
<thead>
  <tr>
    <th>Unit System</th>
    <th>Length</th>
    <th>Mass</th>
    <th>Time</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>SI</td>
    <td>(1.49598e+11)m</td>
    <td>(1.98850e+30)kg</td>
    <td>(86400)s</td>
  </tr>
  <tr>
    <td>AU</td>
    <td>(1)AU</td>
    <td>(1)M_Solar</td>
    <td>(1)D</td>
  </tr>
  <tr>
    <td>Unity</td>
    <td>(2500)x</td>
    <td>~(333,000)m</td>
    <td>(1)t</td>
  </tr>
</tbody>
</table></div>

From the table above it can be inferred that 2500x=1AU, 1m=1M and 1t=1D, which whilst poses a problem for rendering the sizes of Celestial bodies and simulating orbits to scale it is a good enough choice to shrink the physical size of the Solar System into Unity. A new [Excel Datasheet](https://1drv.ms/x/s!AmE2NJQPF5Ygn8svs-9-Q0ELnedphw?e=LlOCHI) should be accessible to all to show how properties were calculated and converted.
> The need to define a new unit system could potentially be avoided with the use of double-precision data types and more complex methods, but this was beyond the scope of the project. This may have a domino effect, requiring a new physics system as the `Rigidbody` component may become obsolete.

# Gravity
Once a choice of units is made and scaling of values can be done, the next step is to also redefine the units of any physical constants that will be used in our calculations. An example of this is the gravitational constant G which can be done using Kepler's Third Law for a known case. With this change, the gravitational force between two GameObjects can correctly be calculated for the simulation space and applied to them through a custom script component. This is what `Gravity.cs` does every `FixedUpdate()` [(see here)](https://github.com/CASE-R/VRSS-Simulator/blob/be78ca7119a76e5a46221678d3dc9e5dccc1bdd6/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Simulation/Gravity.cs):
```c#
public void GravityCalc()
    {
        for (int i = 0; i <= celestialList.Length - 1; i++) // Links index i to a celestial object in the array
        {
            for (int j = i + 1; j <= celestialList.Length - 1; j++) // Pairs index i with the index j that corresponds to the next celestial object
            {
                float mass_i = celestialList[i].GetComponent<Rigidbody>().mass; // Assigns mass values that are entered via the editor
                float mass_j = celestialList[j].GetComponent<Rigidbody>().mass;

                Vector3 direction = (celestialList[j].transform.position - celestialList[i].transform.position).normalized; // Finds a unit vector to describe the direction from one object to the other

                Vector3 gravForce = ((simSettings.gravitationalConstant * mass_i * mass_j) / (Mathf.Pow(Vector3.Distance(celestialList[j].transform.position, celestialList[i].transform.position), 2))) * direction; // Calculates the gravitational force vector

                celestialList[i].GetComponent<Rigidbody>().AddForce(gravForce); // Applies the force vectors to each celestial object, simulating gravitation towards each other at that moment
                celestialList[j].GetComponent<Rigidbody>().AddForce(-gravForce);
            }

        }
    }
```
The code snippet shows an optimised method of calculating the required parameters between two Celestial objects from a GameObject array called `celestialList`, which essentially iterates once through all possible pairs and apply Newton's Third Law at the end to half the number of calculations made per call/update. This does have a slight advantage over the gravity script used in [Coderious's tutorial](https://www.youtube.com/watch?v=kUXskc76ud8), allowing better performance with a higher n-body simulation (n<40) but is nothing like what is achievable with the use of compute shaders in N-Body simulations i.e. [this blog](https://tzaeru.com/compute-shader-basics-with-unity/).
> This could perhaps be a future task to replace the gravity system with this, freeing up a large percent of resources. This was not implemented at first as it seemed like it was beyond what was necessary.

## Initialising Orbits
In order to induce correct orbits with physics, we will need to apply velocity to each Celestial body based on their starting positions relative to their host/the nearest body. The most convenient way would be to create a similar loop found in `Gravity.cs` and apply the [Vis Viva Equation](https://en.wikipedia.org/wiki/Vis-viva_equation) for elliptical orbits to every celestial. Not only could this require many calculations on startup, but it could also cause an imbalance between the resultant (gravitational) force and resultant velocity vector acting on one body at any moment in time. The latter actually posed a problem to the simulation, causing inaccuracies in the elliptical orbits of a many-body simulation.

To work around this issue, a tier system was introduced to the GameObject Hierarchy where Celestial objects would be parented to others based on what we already knew about the system. For example, the general tier system would go `Star > Planet > Moon` which would mean the Sun would parent *all* planets and where applicable some planets i.e. Earth would parent a moon.

<div align="center">
        <img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/CelestialHierarchyBefore.png" alt="Image of Celestial Hierarchy in the Unity Editor showing the tiered system before orphaning" width="128" >
        <img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/CelestialHierarchyAFTER.png" alt="Image of Celestial Hierarchy in the Unity Editor showing the tiered system after orphaning" width="128" >

</div>


This is put into practice using [InitialiseVelocity()](https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Simulation/InitialiseVelocity.cs#L5), which contains a series of checks within a for loop for a "Celestial" child object. Hence this executes throughout the `celestialList` and only executes completely for `Star > Planet` and `Planet > Moon` pairs. During this all orbital parameters are taken from an [external script](https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Entity/CelestialProperties.cs) `CelestialProperties.cs` attached to the Celestial PreFab where these values are entered in the inspector beforehand.

<details><summary>Pseudo-code for InitialiseVelocity()</summary>
<ol>
<li>Begin <code>foreach</code> loop for the "parent" GameObject.</li>
<li>Find child count of the current parent object.</li>
<li>Begin <code>for</code> loop through each child object using <code>transform.GetChild(i)</code> and check if <code>child[i]</code> has the tag "Celestial".</li>
<li>If the above is true, apply Vis Viva equation to velocity of the Rigidbody component of the child object.</li>
<li>Once velocities are calculated and applied, the parent of each celestial must be stored in a <code>public List&lt;GameObject&gt; celestialParents</code> to be used later on when restarting the scene.</li>
<li>Finally, invoke a new method to reparent all celestials to be direct children of the <code>System</code> GameObject used to contain all Solar System objects a couple of seconds after the above steps are complete. The reason for this is explained later in the <a href="https://github.com/CASE-R/VRSS-Simulator/wiki/Understanding-The-Simulator#implementing-virtual-reality-vr">VR section</a>
</ol>
</details>

It is important to note that to get correctly modelled elliptical orbits, the shape, orientation and position must also be defined for each Celestial so that we get a non-flat Solar System with eccentric orbits like Mercury's. For detailed information on this, see the [Fundamentals of Astrophysics](https://cmp.felk.cvut.cz/~kukelova/pajdla/Bate,%20Mueller,%20and%20White%20-%20Fundamentals%20of%20Astrodynamics.pdf) textbook which was used to understand how these work but to summarise we take an starting reference orbit (i.e. Earth's orbit) and rotate and resize it in 3D space to mirror what we would see for other planets using quaternion rotations. 
> See `CelestialProperties.cs` to see where and how these are done.

 This avoids the need for complex setup by using a combination of "Heliocentric-Ecliptic" and "Perifocal" coordinate systems which lets us treat the Sun as the origin of our system and the Earth's orbit as the ecliptic plane. This is different to positioning the `System` GameObject at the origin of worldspace, which itself is not used in physics calculations and only to hold scripting components for the simulation in general.
> Full detail can by found in [CASE-R's](https://github.com/CASE-R) BSc report by clicking the below diagram.
<div align="center">
      <a href="https://qaiser-khan.notion.site/qaiser-khan/Home-611037534bcd40069d14fcf72ea6057c?v=7b9ff0510b974be59373a3bda82215ea&p=756ccf120db34ddc9abc63066cbdf8b7">
         <img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/OrbitOrientation.JPG" alt="Diagram showing an orbit with respect to the ecliptic plane and how it is rotated using orbital elements" width="768"/>
      </a>
</div>

# Celestial Objects
Each Celestial object in the simulator is based off 1 of 2 PreFab models, these models mostly differ by the inclusion of a script that generates a ring mesh to model planetary rings from [Board To Bits'](https://www.youtube.com/watch?v=Rze4GEFrYYs) tutorials. These are dragged into the scene hierarchy and edited from the inspector within the scene meaning each Celestial becomes unique across each scene
<div align="center">
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/CelestialPF.png" alt="Image of CelestialPF GameObject Structure" />
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/CelestialRingsPF.png" alt="Image of CelestialPF GameObject Structure including the Ring Mesh" />
</div>

## GameObject Structure
Within each PreFab, there is a structured list of GameObjects with unique purposes given by the scripting components they hold. These are summarised in the table below, where it is expected that you look at the linked documentation to better understand its function. Only when it is unclear, will further details be given.

<details><summary>Celestial PF Overview</summary>
Items marked with an asterisk <code>*</code> are specific to the <code>CelestialRings PF</code> image.
<div class="tg-wrap" align="center"><table>
<thead>
  <tr>
    <th>GameObject</th>
    <th>Components</th>
    <th>Component Documentation</th>
    <th>Overview</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>CelestialPF</td>
    <td><code>Transform</code>, <code>Rigidbody</code>, <code>Celestial Properties</code>, <code>Rigidbody Shift Controller</code>, <code>XR Grab Interactable</code>, <code>Starlight</code>, <code>Sphere Collider</code></td>
    <td><a href="https://docs.unity3d.com/ScriptReference/Transform.html">Transform</a>, <a href="https://docs.unity3d.com/ScriptReference/Rigidbody.html">Rigidbody</a>, <a href="https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Entity/CelestialProperties.cs">CelestialProperties.cs</a>, <a href="https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/FloatingOrigin/RigidbodyShiftController.cs">RigidbodyShiftController.cs</a>, <a href="https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.0/manual/xr-grab-interactable.html">XRGrabInteractable.cs</a>, <a href="https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Simulation/Starlight.cs">Starlight.cs</a>, <a href="https://docs.unity3d.com/ScriptReference/SphereCollider.html">Sphere Collider</a>,</td>
    <td>This is the main object for a Celestial, all physics and simulator mechanics are applied to this as it parents all other listed GameObjects. It is here where properties, VR player interactions and light positioning are managed. This is also given the <code>Celestial</code> tag and this is placed on the <code>Grab</code> layer (see below).</td>
  </tr>
  <tr>
    <td>Sphere</td>
    <td><code>Transform</code>, <code>Sphere (Mesh Filter)</code>, <code>Mesh Renderer</code>, <code>Sphere Collider</code>, <code>Planet Ring Mesh Generator*</code>, <code>Material</code></td>
    <td><a href="https://docs.unity3d.com/Manual/PrimitiveObjects.html">Primitive Sphere</a>, <a href="https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Entity/PlanetRingMeshGenerator.cs">Planet Ring Mesh Generator*</a></td>
    <td>This manages the main rendering of a Celestial object, and in some cases its planetary rings. This is placed on the <code>Collisionless</code> layer to avoid any collisions/interactions with anything in the active scene.</td>
  </tr>
  <tr>
    <td>Sphere Ring*</td>
    <td><code>Transform</code>, <code>(Mesh Filter)</code>, <code>Mesh Renderer</code>, <code>Material</code></td>
    <td><a href="https://github.com/CASE-R/VRSS-Simulator/blob/main/VR%20Solar%20Sys%20Simulator/Assets/Scripts/Entity/PlanetRingMeshGenerator.cs">Planet Ring Mesh Generator*</a></td>
    <td>The above applies here also, except this is purely generated as a result of the above and custom materials are applied for unique rings.</td>
  </tr>
  <tr>
    <td>Spot Light</td>
    <td><code>Transform</code>, <code>Light</code></td>
    <td><a href="https://docs.unity3d.com/ScriptReference/Light.html">Light</a></td>
    <td>This works as part of the lighting system workaround implemented due to the drawbacks of using a single point light source for the Sun. This is positioned by <code>Starlight.cs</code> to recreate the incoming light rays from the direction of the Sun. The layer this is on should not matter.</td>
  </tr>
  <tr>
    <td>Trail</td>
    <td><code>Transform</code>, <code>Trail Renderer</code></td>
    <td><a href="https://docs.unity3d.com/Manual/class-TrailRenderer.html">Trail Renderer</a></td>
    <td>This allows a visual indicator of where a Celestial has most recently travelled, and is linked to the <a href="https://github.com/CASE-R/VRSS-Simulator/wiki/Understanding-The-Simulator#floating-origin">Floating Origin</a> implementation. The layer this is on should not matter.</td>
  </tr>
  <tr>
    <td>LatchDetector</td>
    <td><code>Transform</code>, <code>Sphere Collider</code></td>
    <td></td>
    <td>This is used for the aim-assist feature when trying to interact with Celestials using ray interactors. It is placed on its own <code>LatchDetection</code> layer for this purpose.</td>
  </tr>
</tbody>
</table></div>

</details>

## Colliders & Layers
The use of several colliders and layers allows you to have flexibility in triggering custom events and interactions for your own scripts. An example of this is using a collider to detect when a player enters a region so that you can make something appear like text. This is because colliders in Unity can be used for both physics collisions as well as non-physical detection. Examples of the different uses for colliders in the simulator are:
1. **VR Interactions;** Allowing users to grab objects with VR input and have other actions
2. **Proximity Detection;** Detecting what the closest Celestial is to a point
3. **Aim Assist;** Detecting when users are trying to target a Celestial with a ray renderer without intention to affect it in anyway
4. **Floating Origin;** Triggering an Event to shift the entire world and reset the user back to support large world sizes

<div align="center">
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/LayerCollisionMatrix.png" alt="Image showing Layer Collision Matrix in Physics settings" width=320/>
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/Tags%2BLayers.png" alt="Image showing Tags & Layers in Inspector View" width=384/>
</div>

Using the Collision Matrix, we can determine how layers collide with each other without directly impacting each other and even themselves. In practice this means we can have Celestial objects collide like marbles but UI objects that require colliders will not collide with anything but the rays used to grab and move UI panels around. It is also important to understand that whilst these can mostly be managed from within the Editor itself to create trigger custom events, it is sometimes necessary to understand [layer masks](https://docs.unity3d.com/Manual/Layers.html) which are particularly useful in proximity detection and using `Physics.OverlapSphere()` to check for colliders in a defined spherical region.

<details><summary>Layer Mask Table</summary>
<div class="tg-wrap" align="center"><table>
<thead>
  <tr>
    <th>Layer Name</th>
    <th>Layer #</th>
    <th>Layer Mask</th>
    <th>Purpose</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Default</td>
    <td>0</td>
    <td>1 &lt;&lt; 0</td>
    <td>Default layer for collisions to take place.</td>
  </tr>
  <tr>
    <td>TransparentFX</td>
    <td>1</td>
    <td>1 &lt;&lt; 1</td>
    <td>"Lens flares will show through the collider of an object on this layer etc." <a href="https://answers.unity.com/questions/44112/default-tags-and-layers-in-unity.html">See here</a></td>
  </tr>
  <tr>
    <td>Ignore Raycast</td>
    <td>2</td>
    <td>1 &lt;&lt; 2</td>
    <td>"An object on this layer will be ignored by raycasts (including OnMouseOver, etc.)." <a href="https://answers.unity.com/questions/44112/default-tags-and-layers-in-unity.html">See here</a></td>
  </tr>
  <tr>
    <td>Grab</td>
    <td>3</td>
    <td>1 &lt;&lt; 3</td>
    <td>Objects on this layer can be grabbed by the user when they aim with either controller and the ray, then pressing <code>Axis1D.PrimaryHandTrigger</code>.</td>
  </tr>
  <tr>
    <td>Water</td>
    <td>4</td>
    <td>1 &lt;&lt; 4</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>UI</td>
    <td>5</td>
    <td>1 &lt;&lt; 5</td>
    <td>Objects on this layer are considered as UI, and thus will not collide with anything but raycasters. This will allow the user to control the simulation via UI in a VR environment.</td>
  </tr>
  <tr>
    <td>GrabUI</td>
    <td>6</td>
    <td>1 &lt;&lt; 6</td>
    <td>This is for specific UI GameObjects that can be grabbed by the player like with the <code>Grab</code> layer except it is independent of other GameObjects like Celestials.</td>
  </tr>
  <tr>
    <td>Collisionless</td>
    <td>7</td>
    <td>1 &lt;&lt; 7</td>
    <td>Objects on this layer will not collide with anything, including rays. This is useful for render objects like the sphere and rings of any Celestial.</td>
  </tr>
  <tr>
    <td>LatchDetection</td>
    <td>8</td>
    <td>1 &lt;&lt; 8</td>
    <td>Objects on this layer are used to help focus the targeting of Celestial objects by redirecting the ray renderers. These interact with both physics raycasting and VR raycasting.</td>
  </tr>
</tbody>
</table></div>
</details>

# Floating Origin
One of the major changes in this 2nd iteration of the VRSS Simulator is the addition of the "Floating Origin" technique which is a workaround Unity's limit on world size. Using this allows you to increase the world size by a considerable factor, giving a much better sense of scale when traversing the simulator during runtime. Although testing the limit of this, the unit system was redefined to scale distances by a 25x hence the inconsistency between the old unity units and the unity units in [Units & Scaling](https://github.com/CASE-R/VRSS-Simulator/wiki/Understanding-The-Simulator#units--scaling).

The "Floating Origin" technique confines the movement of the player to a local region centered around the origin of your scene, and transforms the entire world by an offset and reset the player to the origin to give the illusion that they are traversing the world around them. This maintains a consistent level of resolution of transform data between objects as this is the effect of single-point float variables in most engines. This is best shown in [Bound Fox Studios' Tutorial](https://youtu.be/FugxNnNW8Zo) and/or the accompanying [blog tutorial by Manuel Reuber](https://manuel-rauber.com/2022/04/06/floating-origin-in-unity/). These tutorials and some tips from the creators actually helped guide the implementation of a Floating Origin here.

<div align="center">
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/FloatingOriginSceneView.png" alt="Image showing FloatingOrigin setup in Scene view with points of interest marked in pen" width=1024 />
</div>

Due to time constraints, a full walkthrough of what was done will not be written here especially as the above tutorials mostly apply. The main difference is how the `TrailRendererOriginShiftController.cs` script is setup and used in this simulator. Given that each Celestial object consists of different components that are shifted upon the `OriginShiftEvent` i.e. Rigidbody, Transform and Trail Renderers it became a problem trying to shift the trail renderer positions every time for each trail object. To work around this, the script was rewritten to iterate through a list of trail renderers and shift these positions after collating them via the `celestialList` upon startup.
<div align="center">
<img src="https://github.com/CASE-R/VRSS-Simulator/blob/main/Images/TrailRendererShiftScriptExample.png" alt="Image showing TrailRendererOriginShift script in effect, read to shift a list of Trail Renderers" width=512/>
</div>

# User Experience

## Implementing User Interface (UI)

## Implementing Virtual Reality (VR)