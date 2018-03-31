Contents:
=================

* [I. Setting up the blender Scene](#i-setting-up-the-blender-scene)<br>
     * [Georeferencing setup](#a-georeferencing-setup)<br>
     * [Adjusting viewport display parameters](#b-adjusting-viewport-display-parameters)<br>
* [II. Modeling the terrain](#ii-modeling-the-terrain)<br>
     * [Importing the terrain surface](#a-importing-the-terrain-surface)<br>
     * [Shading the terrain object](#b-shading-the-terrain-object)<br>
* [III. Modeling the water features](#iii-modeling-the-water-features)<br>
     * [Importing the water raster](#a-importing-the-water-raster)<br>
     * [Shading the water object](#b-shading-the-water-object)<br>
* [IV. Modeling vegetation patches](#iv-modeling-vegetation-patches)<br>
     * [Importing the vegetation models](#a-importing-the-vegetation-models)<br>
     * [Shading the vegetation models](#b-shading-the-vegetation-models)<br>
     * [Populating trees with particle systems](#c-populating-trees-with-particle-systems)<br>
     * [Replicating particle settings](#d-replicating-particle-settings)<br>

Required software and materials
=================
* Download and install latest version of Blender from [here](https://www.blender.org/download/).
 [here](https://github.com/domlysz/BlenderGIS/wiki/Install-and-usage).
* Download and unpack sample_data folder from [here](https://github.com/ptabriz/geodesign_with_blender/blob/master/landscape/sample_data.zip)

## I. Setting up the blender Scene
__GUI__
* Run Blender and open the file "shading_earth.blend".
* Select the default ``Cube`` object in 3D viewport and delete it (right-click on the object > press delete > ok )
* Set ``render engine`` to "Cycles". You can find it in the top header, the default is "Blender Render"
* To increase the _Lamp_ elevation and change the Lamp type to "Sun" for appropriate lighting:
    * Left click on the ``Lamp`` object in ``Outliner`` (on the right side with objects' list) to select it
    * Go to ``Properties editor`` > ``Object`` (the orange cube icon) > ``Transform`` section > in the ``Location`` matrix, change the *Z* value to 1000 (see below figure if needed)
* To change lamp type to Sun and increase the emission:
    * In ``Properties editor`` > ``Lamp`` (two icons to the right of the ``Object`` icon) > expand the ``Lamp`` section > Change lamp type to *Sun*
    * Expand the ``Nodes`` section > Click on ``Use Nodes`` to enable modifying Sun parameters.
    * Set the ``Strength`` parameter to 6.00

|![Blender Viewport](images/example_landscape/figure_lamp.JPG) Changing the lamp elevation|
|:---:|


## I. Draping the sattelite imagery using Image texture node

In this step, we drape the satellite imagery as a ``Image Texture`` node connected to ``Diffuse BSDF`` shader Node. We will also learn how to use ``Texture Coordinate`` node to assign the equirectangular texture to the spherical surface of the earth object.

* Select the Earth_sphere object (using right_click)".
* Go to ``Properties tab`` > ``Material`` > press `` + New`` button to create a new Material. Rename the Material to *Globe*.
* Upon material creation a Diffuse Shader is automatically added which can be seen in the ``Node_editor`` (see figure below, left).
* To add the satellite image as a texture image:
  * In the ``Node editor``, bottom header click on ``Add`` menu and go
  to ``Texture`` > ``Image Texture``.
  * In the Texture node Click on the folder icon to browse a new image.
  * Navigate to the folder *sample_data* > Select *Albedo.jpg*.
  * In the ``Image Texture``, third dropdown option change ``Flat`` to ``Sphere``
  * Connect the ``Color`` output of the Image Texture node to ``Color`` output of the Diffuse node.
* Since the globe does not have a flat surface, we need to adjust the texture dimensions so that it drapes to the globe surface. For that we use a ``Texture Coordinate`` node:
  * From the ``Node editor``, bottom header click on ``Add`` menu and go
  to ``Input`` > ``Texture Coordinate``.
  * Connect the *Generated* output to the *Vector* input of the ``Image Texture`` node. You will see that the globe image is nicely draped onto the sphere surface  </br>
* Select ``Viewport Shading`` to ``Render`` to see the sphere object rendered.

<span style="color:red">``Note:``</span> Generated option in texture coordinate node creates automatically-generated texture coordinates from the vertex positions of the mesh without deformation, keeping them sticking to the surface. [see Blender Manual for more info](https://docs.blender.org/manual/en/dev/render/cycles/nodes/types/input/texture_coordinate.html)


|![Blender Viewport](images/shading/node_1.JPG) Changing the lamp elevation|![Blender Viewport](images/shading/render_solid.JPG) Changing the lamp elevation|
|:---:|:---:|


|![Blender Viewport](images/shading/node_2.JPG) Changing the lamp elevation|
|:---:|

|![Blender Viewport](images/shading/render_diffuse.JPG) Changing the lamp elevation|
|:---:|
<br/>

__Text editor__
``` Python
import bpy
import os
filePath = os.path.dirname(bpy.path.abspath("//"))
satImg = os.path.join(filePath, 'Albedo.jpg')

earthObj = bpy.data.objects["Earth_sphere"]
earthObj.select = True
# Create a new material and assign it to the DSM object # 3


mat = (bpy.data.materials.get("Globe") or
       bpy.data.materials.new("Globe"))

earthObj.data.materials.append(mat)

# Get material tree , nodes and links #
mat.use_nodes = True
node_tree = mat.node_tree
nodes = node_tree.nodes
links = node_tree.links

diffuseNode = nodes["Diffuse BSDF"]
diffuseNode.location = (300,400)

satNode = nodes.new("ShaderNodeTexImage")
#satNode.select = True
nodes.active = satNode
satNode.image = bpy.data.images.load(satImg)
satNode.projection = 'SPHERE'
satNode.location = (10, 350)
links.new (satNode.outputs["Color"], diffuseNode.inputs["Color"])

coordNode = nodes.new("ShaderNodeTexCoord")
links.new (coordNode.outputs["Generated"], satNode.inputs["Vector"])
coordNode.location = (-200, 500)

```
## II. Generating the earth surface roughness using Bump node
In this step, we use the elevation image map to represent the roughness of earth surface. For doing that we create a ``Bump`` node and assign the elevation map as a *Height* parameter.

* Change ``Viewport Shading`` mode back to ``Material``
* To add the ``Bump`` Node:
  * In the ``Node editor``, bottom header click on ``Add`` menu and go
to ``Vector`` > ``Bump``.
  * Connect *Normal* output of the Bump node to *Normal* input of the Diffuse node.
* To add the elevation image as bump map:
  * Add a new ``Image Texture`` node (described in step I).
  * Click on the folder icon to browse a new image
  * Navigate to the folder *sample_data* > Select *Bump.jpg*.
  * In the ``Image Texture``, third dropdown option change ``Flat`` to ``Sphere``
* Connect the *color* output of the ``Image texture`` node to the *height* input of the ``Bump`` node.  
* Set the *Strength* parameter of the bump node to *1000*
* Connect the *Generated* output of the ``Texture Coordinate`` node to the *Vector* input of the ``Image Texture`` node.
* Set  3D Viewport Shading to ``Render`` to explore the new surface.

|![Blender Viewport](images/shading/node_3.JPG) Changing the lamp elevation|
|:---:|

|![Blender Viewport](images/shading/render_bump.JPG) Changing the lamp elevation|
|:---:|

## III. Illuminating the earth in night using Emission shader
In this step, we illuminate the earth using the night time satellite imagery. First, we use ``Emission`` node and ``Image Texture`` node to assign the night-time imagery. Then, we use ``Mix Shader`` node to combine the Emission and Diffuse (created in step I and II) nodes.

* Change ``Viewport Shading`` mode back to ``Material``
* To create the ``Emission`` node :
  * In the ``Node editor``, bottom header click on ``Add`` menu and go
to ``Shader`` > ``Emission``.
  * In the node panel, set the *Strength* parameter to *10*
* To add the elevation image as bump map:
  * Add a new ``Image Texture`` node (described in step I).
  * Click on the folder icon to browse a new image
  * Navigate to the folder *sample_data* > Select *night_lights.png*.
  * In the third dropdown option of the node, change ``Flat`` to ``Sphere``
* To create the ``Mix Shader`` node:
  * From the bottom header select ``Add`` menu and go
  to ``Shader`` > ``Mix Shader``.

* Connect the *Generated* output of the ``Texture Coordinate`` node to the *Vector* input of the new ``Image Texture`` node.
* Connect the *Color* output of the ``Texture Coordinate`` node to the *Color* input of the new ``Emission`` node.
* <span style="color:red">Disconnect</span> *Surface* input of the ``Material Output`` node and replace it with the *Shader* output of the ``Mix Shader`` node.
* Connect the *BSDF* and *Emission* outputs of the Diffuse and Emission nodes to the upper and lower *Shader* inputs of the ``Mix Shader``, respectively.

* In the Mix shader node panel, adjust the *Fac* (factor) parameter to adjust the mixture level. e.g., *0.500* means that both shaders are equally mixed.

|![Blender Viewport](images/shading/node_4.JPG) Changing the lamp elevation|
|:---:|

|![Blender Viewport](images/shading/render_emission.JPG) Changing the lamp elevation|![Blender Viewport](images/shading/render_emission_2.JPG) Changing the lamp elevation|
|:---:|:---:|

## IV. Creating the day/night split using ``Color Ramp`` and ``Camera`` node

In this step we use the ``Color ramp`` node to partly mask the earth surface to day and night portions. Then, we will link the position of the division line to the scene camera position using ``Camera data`` node so that the day/nigh division change dynamically as camera rotates around the earth. We will add extra control over the position and rotation of division line using a ``Mapping`` node. From previous step we learned how the Factor (*Fac*) parameter of Mix Shader node adjusts the contribution degree of each of the two shaders. The factor can also be controlled by a map such as a gradient map to control the mixture spatially.

* Change ``Viewport Shading`` mode back to ``Material``

To add the Color ramp Mode

|![Blender Viewport](images/shading/node_5.JPG) Changing the lamp elevation|
|:---:|






























In this step, we use ``alpha mapping`` to separate the oceans from the land and enhance its color.


In this final step, we shade the clouds using the volumetric shaders.  
