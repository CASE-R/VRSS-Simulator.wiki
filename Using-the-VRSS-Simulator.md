Once loaded into the simulator, you should find yourself in front of the main menu screen allowing you to choose which scene to load or to exit it.
<p href="https://scontent-lcy1-1.xx.fbcdn.net/v/t39.2365-6/64700495_622041714964602_2286289187051143168_n.png?_nc_cat=106&ccb=1-7&_nc_sid=ad8a9d&_nc_ohc=qEwcQTc70IUAX-3c76g&_nc_ht=scontent-lcy1-1.xx&oh=00_AT_Wrw5V7Fqq3cKytDUH6PoIzEwb7PoNFkOyrBuGK3RlPQ&oe=62D6C8A5" align="center">
    <img src="https://scontent-lcy1-1.xx.fbcdn.net/v/t39.2365-6/64700495_622041714964602_2286289187051143168_n.png?_nc_cat=106&ccb=1-7&_nc_sid=ad8a9d&_nc_ohc=qEwcQTc70IUAX-3c76g&_nc_ht=scontent-lcy1-1.xx&oh=00_AT_Wrw5V7Fqq3cKytDUH6PoIzEwb7PoNFkOyrBuGK3RlPQ&oe=62D6C8A5" width="512">
</p>

# UI Interaction
Interacting with any UI feature requires you to aim with either controller and pressing `Button.One` once the ray interactor changes colour.
> For example, using the right controller this would be the `A` Button.

Some UI panels will be unpinnable from world space, just like much of the standard Quest UI except it must be gripped using the `PrimaryHandTrigger` on the side of a controller when the ray interactor is targeting and turns green.

# User Movement And Interaction
User Movement is mostly controlled using both thumbsticks and index triggers to control motion and orientation.
User Interaction is mostly controlled by pressing buttons during a ray interaction. This applies to both UI interaction and scene interaction where a user may grab a Celestial object.

<div class="tg-wrap" align="center"><table>
    <tr>
        <td>Controller</td>
        <td>Input</td>
        <td>Output</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Axis2D.PrimaryThumbstick</code></td>
        <td>Rotate Player</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Button.PrimaryThumbstick</code></td>
        <td>Ascend</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Axis1D.PrimaryIndexTrigger</code></td>
        <td>Throttle</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Button.One</code></td>
        <td>Interact w/ UI OR Move Object Inwards</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Button.Two</code></td>
        <td>Move Object Outwards</td>
    </tr>
    <tr>
        <td>Right</td>
        <td><code>Axis1D.PrimaryHandTrigger</code></td>
        <td>Grab Object</td>
    </tr>
    <tr>
        <td>Right</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Axis2D.PrimaryThumbstick</code></td>
        <td>Move Player In Direction of User's Face</td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Button.PrimaryThumbstick</code></td>
        <td>Descend</td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Axis1D.PrimaryIndexTrigger</code></td>
        <td>Brake</td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Button.One</code></td>
        <td>Interact w/ UI</td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Button.Two</code></td>
        <td></td>
    </tr>
    <tr>
        <td>Left</td>
        <td><code>Axis1D.PrimaryHandTrigger</code></td>
        <td>Grab Object</td>
    </tr>
    <tr>
        <td>Left</td>
        <td></td>
        <td></td>
    </tr>
</table></div>