# NoiseBee AutoRoute User Guide

**Version 0.60.28 · Blender 5.x · English**

NoiseBee AutoRoute builds cables between endpoints in Blender. It can route around mesh obstacles, through verified openings and along selected surfaces. Use **Multiple Destinations** for independent cables from a shared Start, or **Multicable** for several wires along a shared route.

## Contents

- [Install and create your first cable](#install-and-create-your-first-cable)
- [Try the launch demo](#try-the-launch-demo)
- [Route details](#route-details)
- [1. Scene](#1-scene)
- [Follow Mesh Surface](#follow-mesh-surface)
- [2. Route and size](#2-route-and-size)
- [3. Cable details](#3-cable-details)
- [4. Edit](#4-edit)
- [5. Cable clips](#5-cable-clips)
- [6. Multicable](#6-multicable)
- [7. Cable Animation](#7-cable-animation)
- [Tools](#tools)
- [Troubleshooting](#troubleshooting)

## Install and create your first cable

1. In Blender, open **Edit → Preferences → Add-ons**. Choose **Install from Disk** from the preferences menu and select the NoiseBee AutoRoute ZIP as downloaded. Enable **NoiseBee AutoRoute** if Blender leaves it disabled.
2. In the 3D Viewport, press **N** to open the sidebar and click **AutoRoute**.
3. At the top of the panel, assign **Start** and **End** using the object pickers. To create a marker, put the 3D Cursor at the desired location and click **+** beside the empty field. Move the cursor before creating the other endpoint.
4. To avoid a mesh, select it in Object Mode and click **Add selected obstacles**. With an existing list, use **1. Scene → Obstacles** and select the complete set of objects you want the cable to avoid before pressing **Add obstacles**. This command replaces the obstacle list with your current eligible selection.
5. Press **Create round cable** or **Auto Route**, whichever is shown at the top. Open **2. Route and size** to set **Cable diameter** and **Wall gap**, then rebuild if needed.
6. Read the status at the top. Open **Route details** for measured clearance, bend information and diagnostics.

## Try the launch demo

Open [NoiseBee AutoRoute Demo.blend](NoiseBee%20AutoRoute%20Demo.blend) with the addon enabled. The blue cable runs through the perforated plate. The orange cable follows the cylinder. The gray cable shows the main route from the common Start.

1. Open **1. Scene → Multiple Destinations**. Open the **Hole End** row and expand **Choose Holes** to see its assigned opening. Press **Build Cable** on that row to recalculate it.
2. Open the **Cylinder End** row. Its **Follow mesh surface** field points to **Cylinder** and its **Surface side** is **Left**. Press **Build Cable** on that row to recalculate the orange route.
3. Enable **Update on Endpoint Movement**. Select the **Cylinder End** marker in the Outliner and press **G** in the viewport. Move it a short distance and watch the orange cable. Press **Esc** to return the marker to its starting position.

## Route details

The header shows setup or routing status, route length and measured clearance when available. Diagnostics give the reason and a suggested action if a solve fails.

1. Expand **Route details** below the main action. Compare **Requested clearance** with **Clearance**. **Bend used** can show a range when the router fits corners individually.
2. If a red diagnostic marker appears, inspect the indicated area and read any object name in the panel. **Dismiss diagnostic** clears the diagnostic display.
3. Use **Viewport summary** to toggle the on-screen legend and **Collision highlights** to show or hide the visual alerts. The calculation time, search cell size and other solver statistics appear when available.

**Route verified** on a destination row reports the routing result. Read the contact warning on that row separately. **Check Cable Collisions** compares cables built under **Multiple Destinations**.

## 1. Scene

### Endpoint actions

- **Create start** and **Create end** place markers at the 3D Cursor.
- **Selection as start** and **Selection as end** use an existing selected object. The object origin determines the endpoint location.
- **Create additional end** places a new marker and adds its row under **Multiple Destinations**.

### Obstacles

1. Select the meshes the route must avoid, then press **Add obstacles**. Click a row to edit that obstacle. The minus button removes the selected entry and the trash button clears the list.
2. Leave **Pass direction** on **Automatic** to let the solver choose a side, or choose **Above**, **Below**, **Left** or **Right**. Left and right use the route direction as a reference, so they may look reversed from another viewing angle.
3. To follow the contour of a particular mesh, see [Follow Mesh Surface](#follow-mesh-surface).

### Through holes

1. Select the perforated mesh and open **Through holes**. Enable **Include irregular openings** if the shape requires it.
2. Click **Create / Update indicators**. The resulting indicators represent openings that the addon could verify. Select an indicator in the viewport or use the arrow in its row to locate it.
3. Under **Choose holes**, tick the openings for the main cable. Use **All**, **Selected** or **None** to change the selection in one action. Enable **Route through holes**.
4. Use **Automatic** traversal order to let the solver arrange the holes. **Optimize order** recalculates the order. In **Manual**, use **Up**, **Down**, and **Remove** to edit the sequence.
5. Use **Cable position → Center** for a centered passage or **Edge** to bias the cable toward the edge within the verified space. In **Edge** mode, use **Around hole** to choose an angle and **Extra wall gap** for additional clearance. **Apply to used holes** copies the position setting to the other included openings.
6. Press **Auto Route**. If the current size exceeds the available opening, use **Suggest size for holes** or **Check size and gap** when offered. Review the proposed diameter and wall gap, then apply the proposal to verify a full route.
7. For a missed opening, expand **Manual assistance**, select **Body to verify**, and supply an Empty with its local Z axis along the bore or a complete circular rim in Edit Mode. Press **Verify opening from selection**. The result still has to pass verification.

Use **Remove invalid indicators** after changing the source geometry. **Remove all indicators** clears the scan markers and their routing references. The existing cable remains visible until rebuilt or cleared.

### Multiple Destinations

Each row shows the End name and icons for surface following and cable status. A check mark means the route was verified. A warning indicates a build issue or cable contact. Click the End name to open its settings and read the full diagnostic.


1. Assign the main **Start**. Open **Multiple Destinations** and choose **Create End** or **Use Existing End**. Each row generates an independent cable from the shared Start.
2. Set the destination object on the row. Expand **Choose Holes** and choose the holes for that cable. Use **Clear Holes** to remove its assignments.
3. Optionally select a mesh in **Follow mesh surface** and choose its **Surface side** on that row. See the dedicated chapter below.
4. Press **Build Cable** on one row or **Build All Cables** for the listed destinations.
5. Enable **Update on Endpoint Movement**. Move a built cable’s endpoint marker to update that cable. Moving the shared Start can update several cables.
6. Use **Check Cable Collisions** after repositioning the markers. Contact warnings identify the other destination cable. Closely spaced destinations can require additional room even when both cables clear the obstacle.

### Guides and points

Open **Guides and points**, then select a **Constraint type**. Use one constraint family for a route.

| Constraint type | Steps |
| --- | --- |
| **Tube guides** | Select the guide meshes and press **Add selected guides**. Check **Passage axis** for each guide. Use **Keep automatic order** or **Order start to end** to arrange the passages. |
| **Guide regions** | Use **Create guide region** or **Use selected region**. Move and scale the region to define a volume the cable must cross. |
| **Route points** | Use **Create route point** or **Use selected point**. Move the marker precisely and arrange the points in traversal order. Use **Local grid size** for local routing resolution and **Lock to next point** to protect a specific span. |

Press **Auto Route** after setting your constraints. Use **Through holes** as its own constraint workflow on the main route.

## Follow Mesh Surface

Use this mode when a cable should trace the shape of a cylinder, sphere or another mesh while retaining a stand-off. The solver uses the evaluated mesh and accounts for **Wall gap** and cable thickness. The free stretches approaching and leaving the surface still have to join the route and clear obstacles. In Orthogonal with Rounded corners, an axial run can blend into the surface with a tangent transition when an ordinary elbow cannot fit. The cable traces accessible crests and valleys when the gap and minimum bend radius allow it.

### Apply it to the main route

1. Open **1. Scene → Obstacles**. Add the mesh if it is missing, then click its row.
2. Enable **Follow mesh surface**. The side controls are now labeled **Surface side**.
3. For an upright cylinder, try **Left** or **Right** to route around the wall. Use **Above** or **Below** to choose a vertical side. The obstacle panel indicates the default surface direction when **Automatic** is selected.
4. Set the desired **Wall gap** under **2. Route and size**. Toggling **Follow mesh surface** refreshes an existing route automatically. Use **Auto Route** to create the first route.
5. For interactive updates on the main path, open **2. Route and size → Live updates** and enable **Update on movement**.

### Apply it to an individual destination

1. Open **1. Scene → Multiple Destinations** and find the required End.
2. Select the mesh in that row’s **Follow mesh surface** field, then set **Surface side**. An empty field uses the scene’s obstacle settings. Choosing a mesh explicitly makes that mesh the surface target for that destination.
3. Use **Build Cable** to create the first cable. Setting or clearing the surface field refreshes an existing cable automatically. Enable **Update on Endpoint Movement** to refresh it when you move the End.
4. When several cables share a lateral surface, the solver tries separated paths on the chosen side. If the End overlaps another cable or the geometry leaves insufficient room, move the End or choose another surface side. The previous valid cable is retained when a rebuild fails.

### Wind a destination cable around a cylinder

1. Under **1. Scene → Multiple Destinations**, pick a circular cylinder in the destination’s **Follow mesh surface** field.
2. Set **Windings** to **0.5** for 180° or **1** for 360°. Use **0** for automatic contour following.
3. Choose **Automatic** to let the solver try both winding directions, or choose **Left** or **Right** to fix the direction. Press **Build Cable**.
4. Enable **Update on Endpoint Movement** to keep the specified angular sweep while moving the End. The winding and its approach must satisfy the wall gap, bend limit and cable separation. If the solver cannot validate a path, it retains the last valid cable and reports the failure on that destination.
5. For this release, use a circular cylinder along its local Z axis and leave **Choose Holes** empty on the winding destination. Other destinations can still use holes.

## 2. Route and size

1. Choose **Automatic** to let the addon select routing settings, or **Manual** to keep direct control of those settings. **Find best route** runs the automatic search.
2. Set **Cable diameter** for a round cable and **Wall gap** for the minimum free space between the cable and an obstacle.
3. Use **Passage offset** when it appears for an eligible rounded orthogonal crossing. **0%** requests the center. Negative values move the crossing toward Start and positive values toward End, within the verified available space.

| Submenu | Use it to |
| --- | --- |
| **Adjust route** | Choose **Route style**, **Corners**, and **Route preference**. Orthogonal routing uses axial runs; Free 3D permits angled routing. **Bend radius** sets the desired corner radius. **Minimum bend rule** sets the physical lower limit as a custom value or a multiple of diameter. **Fit bends to space** allows local adjustments within the applicable limits. **Keep unchanged sections** preserves eligible spans during recalculation. |
| **Live updates** | Enable **Update on movement** for the main route. **Preview bend changes** recalculates when you edit bend settings. Additional destinations use their own live toggle in **Multiple Destinations**. Several simultaneous destination rebuilds may update in succession. |
| **Technical presets** | Select a preset and press **Apply preset**. Review the proposed values, then rebuild the cable. |
| **Advanced precision** | Set **Quality**, **Automatic grid scale**, **Base grid size**, and **Bend segments**. Use **Find narrow passages** and **Fine grid target** when a usable opening is too narrow for the current search. Finer settings increase calculation work. |

## 3. Cable details

1. Enable **Show cable volume** to generate a visible section along the route.
2. Choose **Cross-section**. A round cable uses diameter. Oval and flat sections use width and height. In **Profile orientation**, adjust the start rotation and, for orientation modes that use it, the end rotation. **Route Points** mode can use orientation anchors at route points.
3. Use **Reroute on resize** if a change to the cable size should trigger a new path when required.
4. In **Appearance**, choose a material, set **Profile resolution** and toggle **Close ends**.
5. In **Cut length**, choose an extra percentage or fixed distance. Compare the generated length with the resulting cut length.

### Connectors

1. Open **Connectors**, choose **Cable end**, and assign a **Connector model** or click **Use selected model**.
2. Set **Direction** and **Straight lead**. Use **Use selected face** or **Edit attachment** to define the cable socket. **Flip direction** reverses the attachment direction.
3. Use **Manual adjustments** for scale, offset and rotation. Use **Copy to other end** when both ends should share the setup.
4. In **Connector library**, use **Save current connector** to store the setup and **Use library connector** to reapply it. **Hide replaced objects** and **Show endpoint objects** control visibility while you work.

## 4. Edit

1. Choose **Apply to → All** for a route-wide corner operation, or choose **Selected** and select bend points on the generated curve in Edit Mode. Use **Round corners** or **Sharp corners**.
2. Use **Promote points** to turn selected curve points into routing references, or **Lock sections** to preserve spans.
3. **Rebuild free sections** recalculates eligible unlocked sections. **Restore last route** recovers the previous saved route revision when available.

## 5. Cable clips

1. Enable clips, choose a shape and click **Create / Update clips**. Use a C clip, closed ring, U saddle or custom model.
2. In **Clip dimensions**, set the diameter or cable-following gap, thickness, width, material and any shape-specific options. For a custom model, use **Use selected model** and configure its cable axis, offset, rotation and scale under **Model alignment**.
3. Choose **Distribution** by count or spacing. Use the range controls to limit where clips appear along the route.
4. Select clips in the viewport or list. Use **Apply angle to selected**, **−90°**, **+90°**, or **Rotate with mouse (R)**. Choose the rotation mode to apply a common angle or add an offset.
5. Open an individual clip’s settings to adjust its placement by distance or percentage, offset and rotation. Use **Move selected** and **Reset selected** for batch edits. **Remove all clips** clears the generated clips.

## 6. Multicable

1. Build the route, open **Multicable**, and enable the bundle. Set the count and choose a layout. Adjust any layout-specific controls, such as grid columns or a center cable.
2. Set the per-cable section, spacing and bundle orientation. The **Bundle envelope** is the overall space reserved for routing, holes and clip fit.
3. Enable **Twisted cables** when needed and set the pitch, direction and straight leads. Read the effective pitch if the solver adjusts the requested value to fit.
4. Click **Create / Update bundle**. Use the wire list to assign materials and review cut lengths. **Color unassigned cables** gives the remaining wires distinct colors.

## 7. Cable Animation

1. Generate the cable, bundle or destination cables you want to animate.
2. Open **Cable Animation**. Set **Apply to** to **Selected Cables** or **All Cables**. For selected scope, select the generated cable objects in the viewport or Outliner.
3. Set **Direction**, then **First Frame** and **Last Frame**. Press **Apply Cable Animation** and scrub the timeline to preview the progressive reveal along the route.
4. Use **Remove Cable Animation** with the same scope to restore the full visible cable. This panel reveals geometry along an existing path. Use the routing live controls for endpoint movement during editing.

## Tools

- **Viewport summary** controls the on-screen legend. **Collision highlights** controls the visual warning overlay.
- **Repair scene data** checks and repairs stored AutoRoute references. Read the result in the panel.
- **Clear route** removes the generated main route. **Remove hole indicators** clears the scan markers when available.
- **Test scene → Create test scene** replaces the AutoRoute setup in the current scene. Run it in a new scene or a working copy.
- Check the version label at the bottom of **Tools** when reporting a problem.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **Set start and end** | Assign two distinct endpoint objects in the header. Check object origins and marker positions. |
| A hole is missing | Rescan the selected mesh. Try **Include irregular openings** or **Manual assistance**, and check that the bore is open at both ends. |
| The cable cannot fit a hole | Compare the opening with the cable section and wall gap. Review **Suggest size for holes** and confirm the revised settings are appropriate for the design. |
| **No route can preserve the Minimum Bend Radius** | Check available space near the marked corner, then review the desired bend and physical minimum. Adjust the setup before reducing a required limit. |
| An additional cable stays still | Press **Build Cable** on its row at least once, enable **Update on Endpoint Movement**, then move the endpoint marker. |
| **Contact with cable …** or **End overlaps another cable** | Inspect the approach and the destination position. Give the cables more room near the affected spot, then rebuild and check collisions again. |
| The live update skips intermediate poses | Complex routes and simultaneous movements can take more than one redraw. Pause at the desired position to let the addon finish, then check the final status. |

