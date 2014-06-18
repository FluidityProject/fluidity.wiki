This page describes a method for creating a movie file containing an animated series of plots from a timeseries of Fluidity output files. The same method will also work for other ordered sets of still images.

The first step to making a movie is creating still image files of the frames that you wish to include in the movie. The easiest way to do this is to first set up the scene in Paraview (load your data, orientate the display as you require, display fields to your requirements) then go to File->Save Animation, set up parameters as required, and click on 'Save Animation'. You can now create a directory for the animation files to be put into, type in a base filename, and select a format to save the files as. Paraview does allow native movie generation, but for this example select JPG files to save a series of still frames which will be processed by the next step.

The Linux application ````mencoder```` can produce compressed ````.avi```` files from a series of still images. For example, say you have created a set of jpg files

````
 Frame001.jpg
 Frame002.jpg
 Frame003.jpg
 ...
 ...
 Frame015.jpg
 Frame016.jpg
 Frame017.jpg
 ...
 ...
 Frame105.jpg
````

_etc_.

then the following command

````
 mencoder mf://*.jpg -mf w=800:h=600:fps=25:type=jpg -ovc lavc -lavcopts vcodec=mpeg4 -oac copy -o output.avi
````

will produce the compressed movie file <code>output.avi</code>. This will play using the executable ````mplayer```` on Linux, or on Windows Media Player for Windows (Quicktime plays AVIs on both Mac and Windows, and mplayer is also available for MacOSX/Darwin if an X11-based player is needed). If you don't have the right codec for Windows Mediaplayer, usually vcodec=msmpeg4v2 will work.

If your output is in another form (_e.g._ ````.ps```` files) then you can convert to ````.jpg```` using ````convert```` (type ````man convert```` for details). If you want to convert an animated ````gif```` to ````avi```` it is best to convert it to a series of still images using ````convert```` and then use ````mencoder```` to build the <code>avi</code> file.

Be careful to put enough zeros in your filenames, otherwise it will process in the order

````
Frame1.jpg -- Frame10.jpg -- Frame11.jpg -- Frame12.jpg -- Frame13.jpg --  Frame14.jpg 
  -- Frame15.jpg -- Frame16.jpg -- Frame17.jpg -- Frame18.jpg --Frame19.jpg
  -- Frame2.jpg -- Frame20.jpg -- Frame21.jpg -- etc...
````

which will give very strange results!