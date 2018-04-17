
<p align="center"><br/>
    <img src="images/UAS_modeling/hero_image.png" alt="my alt text">
</p><br/>

Contents:
=================

[I. Introduction](#i-introduction)<br>
[II. Importing Agisoft wavefront object](#ii-draping-the-satellite-imagery) <br>
[III. Decimating the obj](#iii-creating-the-earth-surface-roughness)<br>
[IV. Refining the surface](#iv-illuminating-the-earth-at-night) <br>
[V. Refining the texture](#v-creating-the-day-night-division) <br>
[VI. Adding materials](#vi-creating-the-clouds) <br>


Required software and materials
=================
* Download and install latest version of Blender from [here](https://www.blender.org/download/).
* Download and unpack sample_data folder from [here](https://github.com/ptabriz/geodesign_with_blender/blob/master/shading/sample_data.zip)
--------------------
||||
|:---:|:---:|:---:|
|<img src=images/UAS_modeling/ortho_uas.png alt="Drawing" style="width: 100%"/> <br>orthophoto|<img src=images/UAS_modeling/relief.png alt="Drawing" style="width:100%"/> <br>relief|<img src=images/UAS_modeling/aspect.png alt="Drawing" style="width:100%"/> <br>aspect
<img src=images/UAS_modeling/water_black.png alt="Drawing" style="width: 100%"/> <br> Waterflow|<img src=images/UAS_modeling/irradiance.png alt="Drawing" style="width: 100%"/> <br> Solar analysis (irradiance map)|<img src=images/UAS_modeling/insolation_time.png alt="Drawing" style="width: 100%"/> <br> Solar analysis (insolation time)

## I. Introduction
In the tutorial, we will get familiar with techniques for importing, processing and rendering UAS data. The sample data at hand consist of mesh, digital surface model (DSM) and series of analysis maps created from UAV nadir and NSWE oblique imagery (250ft). Mesh and Digital surface models has been generated with AGISoft and analysis has been performed in GRASS GIS. Get the full report of the flight survey [here](/images/UAS_modeling/report_UAV_survey.pdf).    



----------------------
## I. Preparing the Blender scene

* Run Blender and open the file "UAS.blend".
* Set ``render engine`` to "Cycles". You can find it in the top header, the default is "Blender Render"

----------------
## II. Importing Agisoft wavefront object
Wavefront object (.obj) is perhaps the most common 3D mesh format, and a very efficient way to transfer the object's geometry and the material. When exporting UAS meshes to wavefront, the mesh geometry is saved in a .Obj file, the texture information in an image file (e.g., Jpeg, PNG), and the material information in a (.mtl) file. The only drawback of Obj files is loss of georeferencing, meaning that when imported in other software they will be located in an arbitrary or software selected origin.
In this step, we will import the mesh file.  

* Go to File > Import > Wavefront objects (.obj) and browse to the sample_data folder
* Select the *centennial_uav.obj*
* In the import options (bottom left side of the import):
  * Change the direction to Z up and X forward (see figure below, left). These parameters are adjusted to the axis direction of the 3D space.
  For example, Z up means that the height axes is defined as Z with positive up.   
  * Make sure that the *Image search* option is activated so you import the mesh and the material.
  * Press enter to finalize the import. Your imported object should look like the image below on the right.
* Switch between Wire, Solid and Material shading modes to examine the surface quality.

|<img src=images/UAS_modeling/import_obj_option.PNG alt="Drawing" style="width: 100%"/>  Wavefront import panel|<img src=images/UAS_modeling/imported_obj.PNG alt="Drawing" width="90%"/> <br>imported object|
|:---:|:---:|

----------------------------
<p align="center"><br/>
    <img src="images/UAS_modeling/memory_info.PNG" alt="my alt text">
</p><br/>

## III. Decimating the mesh
3D meshes exported from Agisoft or similar structure from motion (SFM)
solutions are usually very dense and contain millions of faces that generate a huge file size and consume exorbitant memory for processing.
In Blender's top header you can get live information about the total number of faces in the scene as well as their consumed memory (see figure above). It is possible to decimate them without loosing the surface details. In this step we will use Decimate modifier to decimate the imported mesh.

* Select the imported object *(centennial_UAV)*.
* Change the viewport shading mode to *Wire* so you can better see the surface quality.
* Go to ``Properties Editor`` > ``Modifiers`` tab > ``Add Modifier`` > from the dropdown select ``Decimate``(figure below, left). You will see the decimate panel show up in the properties editor. Notice that the current face count of the object is indicated as *1371299* (figure below, right).
* Click on the ``Ratio`` slider and type in *0.5* (figure below, right). Wait for the process to finish, it may take several seconds depending on your system's computation power.
<br><span style="color:red">``Note:``</span> Do not drag the Ratio slider to avoid freezing and crashes. Use keyboard input instead.  
* You will notice that the face count is reduced to half (685645) and the wireframe shows that the polygons are spaced out.
* Switch the viewport shading to ``Material`` to examine the quality loss.
* In Decimate modifier's panel click on ``Apply`` to finalize the modification. This process may also take several seconds.
</br></br></br>

|<img src=images/UAS_modeling/decimate_modifier.PNG alt="Drawing" style="width: 80%"/> <br>Decimate modifier accessed from the Properties Editor, Modifiers tab|<img src=images/UAS_modeling/decimate_modifier_panel.jpg alt="Drawing" width="100%"/> Decimate modifier panel|
|:---:|:---:|

|<img src=images/UAS_modeling/before_decimation_wire.PNG alt="Drawing" style="width: 100%"/> <br> Before decimation|<img src=images/UAS_modeling/after_decimation_wire.PNG alt="Drawing" width="100%"/> <br> After decimation to 0.5 face count|
|:---:|:---:|

----------------------------
<!--## III. Smoothing the mesh

In this step we use ``Smooth`` modifier to smooth the entire mesh and enhance the overall surface representation.

* Select the *centennial_UAV* object.
* Change the viewport shading mode to *Solid*.
* Go to ``Properties Editor`` > ``Modifiers`` tab > ``Add Modifier`` > from the dropdown select ``Smooth``. You will see the smooth panel show up in the properties editor. Notice that the current face count of the object is indicated as *1371299*.
* Change ``Factor`` parameter to *0.5* and repeat to *3*.
* See how the mesh is changing in the viewport.
* Now change the viewport shading mode to *Material* to see how the smoothing has affected the texture placement.

|<img src=images/UAS_modeling/smooth_modifier.PNG alt="Drawing" style="width: 80%"/> <br>Decimate modifier accessed from the Properties Editor, Modifiers tab|<img src=images/UAS_modeling/decimate_modifier_panel.jpg alt="Drawing" width="100%"/> Decimate modifier panel|
|:---:|:---:|
-->

## IV. Sculpting the mesh
Blender comes with comprehensive sculpting tools that can be used to make local mesh refinements such as flattening a surface, filling a whole, removing the dents, etc.
<br><span style="color:red">``Note:``</span> Sculpting tools are useful for treating existing faces, thus they cannot be used to fill large wholes or reconstruct big chunks of missing data.

* Select the *centennial_UAV* object.
* Change the viewport shading mode to *Solid* so you can better see the surface quality.
* From the viewport's bottom header > switch from ``Object Mode`` to `` Sculpt Mode``. The sculpting panel will show up in viewport's left toolbar in the ``Tools`` tab (figure below).
* Pick an area of your choosing that needs treatment to start experimenting with different brushes.
* General procedure for using sculpting brushes is as following:
  * In the scultping toolbar, click on the Brush thumbnail to see the list of Brushes > select a brush.
  * Each brush has a different functionality.
    * ``Inflate/Deflate`` can be used for extruding depressions or decompressing bumps. You can switch between Inflate and Deflate in the toolbox.
    * ``Smooth`` can be used for leveling and smoothing surfaces.
    * ``Snake Hook`` can be used for dragging the vertices to and close the gaps.
  * Once the brush is selected, hover the mouse over the treatment area in 3D view and click to apply the brush. You can click and drag to continuously apply the treatment.  
  * To change the brush stroke parameters:
    * Adjust the ``Radius`` parameter to increase/decrease the brush size (keyboard shortcut ``[`` and ``]``).
    * Adjust the ``Strength`` parameter to increase/decrease the magnitude of the effect.
  * To snap the brush stroke to a specific direction:
    * Collapse ``Symmetry/Lock`` section and select *X*, *Y* or *Z* parameters.
  * Switch back the object interaction mode to ``Object Mode``.

<p align="center"><br/>
    <img src="images/UAS_modeling/sculpt_mode_panel.jpg">
    <br>
    Sculpting brushes
</p><br/>

<p align="center"><br/>
    <img src="images/UAS_modeling/sculpting_brushes.png" width = "100%">
    <br>
    Sculpt mode selected from bottom header and Sculpting tools appeared in the left toolbar
</p><br/>


|<img src=images/UAS_modeling/before_sculpting.PNG alt="Drawing" style="width: 100%"/> <br> Before decimation|<img src=images/UAS_modeling/before_sculpting.PNG alt="Drawing" width="100%"/> <br> After sculpting to 0.5 face count|
|:---:|:---:|

## V. Refining the texture.
The UAV derived textures often include small imperfections such as black voids. These errors can be partially corrected using ``Texture paint`` tool. Consider Texture Paint as a small photo editing software that allows for editing the textures draped onto the 3D mesh. Like sculpting tools texture paint has variety of brush types. In this tutorial we will only use ``Clone`` brush. As the name suggest, Clone tool copies color information from one area as reference and applies it to another area. The procedure is as follows:

* Select the *centennial_UAV* object.
 viewport's left toolbar in the ``Tools`` tab (figure below).
* Zoom-in on an area of your choosing that needs treatment.
* From the viewport's bottom header > switch from ``Object Mode`` to ``Texture Paint``. The texture paint panel will show up in
* In the texture paint toolbar, click on the Brush thumbnail to see the list of Brushes > select *Clone*.
* Increase/decrease the size of the Brush using the *Radius* parameter (keyboard shortcut ``[`` and ``]``)
* To apply the clone brush
  * Hold ``Ctrl`` key and click on the area that the reference color needs to be picked.
  * Hover the mouse to the area that needs treatment and left-click to paint.

<br><span style="color:red">``Note:``</span> Texture paint can be only applied to areas that have geometry but miss color information. Don't expect to fill-in the mesh voids with this tool.  

<p align="center"><br/>
    <img src="images/UAS_modeling/texture_menu.png">
    <br>
    Sculpting brushes
</p><br/>

|<img src=images/UAS_modeling/before_paint.PNG alt="Drawing" style="width: 100%"/> <br> Before applying texture paint|<img src=images/UAS_modeling/after_paint.PNG alt="Drawing" width="100%"/> <br> After applying texture paint|
|:---:|:---:|

## VI. Draping the GIS analysis
In this step, we drape various analysis maps on the obj surface.
These include Solar analysis, Water flow simulation, and viewshed simulation. The process is simple. We remove the existing material and assign a Diffuse shader with Image texture to drape the images.

* To remove the existing materials:
  * Select the object
  * Go to ``Properties editor`` > ``Material`` > select the material in the material slot > Press ``-`` button to remove the material from the slot.
  * If there are more than one material in the slot, remove all of them to clear the slot.
* To create new material.
  * Create a new material using the ``+`` button and rename it (e.g., water flow)
  * Go to ``Node Editor`` and reconstruct the node network based on the figures below.

Some general tips for adding nodes:

* Make sure that your render engine is set to ``Cycles`` render.
* If you don't have a fast processing computer, do not attempt to change node options, while in ``viewport rendering`` mode. Finalize your modifications in ``Material mode`` and then switch to render.
* Nodes can be added in ``Node Editor`` using ``Add`` menu. For easier access to the nodes use node search.
* Detailed instruction for adding nodes can be found [here](https://github.com/ptabriz/geodesign_with_blender/blob/master/img/hero_shading.jpg).


## V. Importing GIS textures
1. What are the benefits and drawbacks of using DSM vs. Obj ?



Add water flow
Add hillshade
Add solar analysis (day 100)
Animation


## VI. Animation
In this step, we  






1. What are the benefits and drawbacks of using DSM vs. Obj ?
2. How do you think 3D modeling, rendering, animation and Web3D can help your work ?
3. What additional types of textures, animations, GIS data, or interactions you can think of ?
4. Whether and how you would use blender in your project if you knew about it earlier in the semester (maybe we can help you)?
