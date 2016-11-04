There appear to be two places to control color, the ***ColorMap*** file and in the ***Shaders***.

    etc/SARndbox-1.6/HeightColorMap.cpt

ColorMap file is tab/space delimited columns of “cm-from-camera red green blue”. Depth, or the lowest terrain furthest from the camera is first row while terrain height, that closest to camera, is last row.

    -40.0    0   0  80
     -0.75  24 140 205
      0.25  16 122  47
      2.5  232 215 255
     14.0  161 161 161
     25.0  255 255 255

### Shaders
_don't understand this part yet, see [Lava]_

### Troubleshooting

`Terminated Sandbox due to exception: Sandbox::Sandbox: Format error in height color map /home/hello/sandbox/etc/vterrain01.ctp` -- not solved yet. suspect tab/space formatting


### Resources
Color Table Gallery - http://www.ncl.ucar.edu/Document/Graphics/color_table_gallery.shtml

------
Sources:

 - @beldingschools, http://lakeviz.org/forums/topic/after-installation-tweaking/
 - Brent Fraser, http://osgeo-org.1560.x6.nabble.com/gdal-dev-gdaldem-color-relief-color-text-files-td3747375.html 