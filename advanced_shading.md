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


## I. Draping the image texture

In this step, we drape the satellite imagery as a __Texture Image__ map using a __Diffuse BSDF__ shader Node

* Select the Earth_sphere object (using right_click)".
* Go to ``Properties tab`` > ``Material`` > press `` + New`` button to create a new Material. Rename the Material to *Water*.
* As soon as a new material in created, a Diffuse Shader is added by default which will appear in the ``Node_editor`` (see figure below, left).
* To add the satellite image as a texture image:
  *  In the ``Node editor``, bottom header click on ``Add`` menu and go
  to ``Texture`` > ``Image Texture``.
  *  Click on the radio button in the ``Color`` parameter to open a drop-down. From the second column, select *Image Texture*.
  *  Click on ``Open`` and navigate to the folder *sample_data* > Select *Albedo.jpg*.
  * In the ``Image Texture`` third dropdown change ``Flat`` to ``Sphere``
  * Connect the ``Color`` output of the Image Texture node to ``Color`` output of the Diffuse node.
* Since the globe does not have a flat surface, we need to adjust the texture dimensions so that it drapes to the globe surface. For that we use a ``Texture Coordinate`` node:
  * From the ``Node editor``, bottom header click on ``Add`` menu and go
  to ``Input`` > ``Texture Coordinate``.
  * Connect the ``Generated`` output to the ``Vector`` input of the ``Image Texture`` node. You will see that the globe image is nicely draped onto the sphere surface  </br>

<span style="color:red">``Note:``</span> Generated option created automatically-generated texture coordinates from the vertex positions of the mesh without deformation, keeping them sticking to the surface. [see Blender Manual for more info](https://docs.blender.org/manual/en/dev/render/cycles/nodes/types/input/texture_coordinate.html)

  <p style="float: left; font-size: 10pt; text-align: center; width: 49%; margin-right:.5%; margin-bottom: 0.5em;"/>
  <img src="images/shading/node_1.JPG"><br/>
  Alpha mapping procedure

  <p style="float: left; font-size: 10pt; text-align: center; width: 49%; margin-right:.5%; margin-bottom: 0.5em;"/>
  <img src="images/shading/node_1.JPG"><br/>
  Alpha mapping procedure
<br/>

<p style="float: left; font-size: 10pt; text-align: center; width: 60%; margin-right:.5%; margin-bottom: 0.5em;"/>
<img src="images/shading/node_2.JPG"><br/>
Alpha mapping procedure

<p style="float: left; font-size: 10pt; text-align: center; width: 38%; margin-right:.5%; margin-bottom: 0.5em;"/>
<img src="images/shading/render_diffuse.JPG"><br/>
Alpha mapping procedure
</p>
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
## II. Diffuse Node
In this step, we use the elevation image as a __Bump__ map to represent the roughness of earth surface.

In this step, we use ``alpha mapping`` to separate the oceans from the land and enhance its color.
In this step, we use ``Emission shader`` to illuminate the earth using the night time satellite imagery.
In this step, we use the ``Camera Node`` to represent the daytime/nightime of the earth surfaces
In this final step, we shade the clouds using the volumetric shaders.  
