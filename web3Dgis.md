# 3D web GIS with Blend4Web
Contents
========
[I. Setting up the Blend4Web addon](#i-setting-up-the-blend4web-addon)<br>
[II. Exporting blender scene to web format](#ii-exporting-blender-scene-to-web-format)<br>


Required software and materials
=================
* Download and install latest version of Blender from [here](https://www.blender.org/download/).
* Download and install Blender GIS addon from [here](https://github.com/domlysz/BlenderGIS). Installation guide available [here](https://github.com/domlysz/BlenderGIS/wiki/Install-and-usage).
* Download and install Blender4Web Add-on from [here](https://www.blend4web.com/en/downloads/). Make sure to download only the addon.
* Download *3Dwebgis_tutorial_data.blend* from [here](https://github.com/ptabriz/geodesign_with_blender/blob/master/webgis/3Dwebgis_tutorial_data.blend)


[Blend4Web](https://www.blend4web.com/en/)

Blend4Web is a powerful tool for easy publishing and sharing your data online, inside blender. Specially for non-coders, the addon is a convenient tool to create sophisticated interactive models. To take a peek of the Blend4Web functionalities, look at the following applications featured in Blend4Web examples library.<br>
[Everest](https://www.blend4web.com/en/demo/everest_panorama/) <br>
[Low poly rendering](https://www.blend4web.com/en/demo/environment_animation/) <br>

___________________
<img src="images/web3Dgis/Isosurfaces.JPG">


__Example . Isosurfaces__

In this example we use Blend4Web addon to export a 3D model online.
The sample data is borrowed from a project focused on visualizing spatio-temporal patterns of pedestrian behavior using data gathered from public webcams. The data is visualized using an Isosurface created in Paraview. The shape of an isosurface shows the spatio-temporal evolution of pedestrian density. The time axis is represented as a color ramp draped over the isosurface.

#### I. Setting up the Blend4Web addon

`‣ Procedure `
* From the *workshop_materials* directory locate and open *isosurface.blend*
* To setup __Blend4Web__ addon
  * Go to __File__ ‣  __Preferences__ ‣ __addons__ ‣  __install from file__
  * From the directory locate and select the downloaded Blender4web addon in zip format (eg.,*blend4web_addon_17_06.zip*)
  * Make sure that the addon is properly setup and activated.
  * Click __save user settings__ and close the preferences window

#### II. Exporting blender scene to web format

`‣ Procedure `
* To export the blender scene as *.html* using GUI
  * Go to __File__ ‣  __Export__ ‣ __Blend4Web(.html)__
  * Name your file and click on __B4W Export HTML__ button
  * Double click on the html file to open it in the browser

* To export the blender scene as *.html* using editor
  * run the script in the __text editor__ <br>


  ![Blender Viewport](images/web3Dgis/anim_isosurface.gif) <br> Blend4Web interface|
  |:---:|

------------
