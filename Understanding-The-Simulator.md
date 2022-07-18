# Non-Technical Overview
The foundations of the simulator can be broken down into 4 main blocks:
1. **Units & Scaling** > This takes into consideration how celestial objects and the physics being applied are rescaled appropriately for the simulated model.
2. **Physics** > This looks into what is needed to correctly model physics and how to implement it taking into consideration Units & Scaling.
3. **Building The Scene** > This involves assembling GameObjects, PreFabs and other assets to construct the scene in the Unity Engine that is to be simulated.
4. **User Experience** > This details what was done to give the user control of the simulation whilst in a VR environment e.g. constructing UI and tools.

Once these are in place, they can be added to to evolve the simulator into a multi-featured tool to demonstrate gravity between masses.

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

From the table above it can be inferred that 2500x=1AU, 1m=1M and 1t=1D, which whilst poses a problem for rendering the sizes of Celestial bodies and simulating orbits to scale it is a good enough choice to shrink the physical size of the Solar System into Unity. A new [Excel Datasheet]() should be accessible to all to show how properties were calculated and converted.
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

# Celestial Objects

## GameObject Structure

## Colliders & Layers

# User Experience

## Implementing User Interface (UI)

## Implementing Virtual Reality (VR)