[Paraview](http://www.paraview.org/HTML/Index.html) is an open-source, multi-platform
parallel visualization application, which makes use of scalable architecture to reproduce large scale
simulations.

## Starting off with Paraview

### Obtaining Paraview

#### Ubuntu

Paraview is available through the Ubuntu package system and can be installed by typing:

 wajig install paraview

Intrepid provides paraview 3.2.2, Jaunty provides paraview 3.2.3, and Karmic provides paraview 3.4.0. The user should be aware that there are problems with paraview 3.2. In particular, it restricts axis scaling to a 100th of the original, which may well not be sufficient for some oceanographic applications.

When using an AMCG workstation, access to in-house packages for Paraview 3.6.1, which as of this
documentation is the latest version, will be available. To get access from other workstations, the
repository lines for the AMCG repository in the sources.list file are:

 deb http://amcg.ese.ic.ac.uk/debian intrepid main contrib non-free
 deb-src http://amcg.ese.ic.ac.uk/debian intrepid main contrib non-free
 
Be aware they contain a number of other updated packages so if you only want paraview you may want to comment out or remove those lines once you have done the paraview install.

===Direct Download===

To either use a newer version of the software or to simply gain access to paraview without installing
the system’s packages, a pre-compiled paraview client can be downloaded from the paraview web-
site at:

[http://www.paraview.org/paraview/resources/software.html http://www.paraview.org/paraview/resources/software.html]

This download page has pre-compiled client software for 32-bit and 64-bit Windows, Linux, and Mac OS X. You may need administrative privileges on your computer to install the software.

==Running Paraview==

On a Ubuntu system, paraview can be run by typing ’paraview’ into a terminal. NB, when running
it entirely locally it can be heavy on both CPU and graphics card which in turn means it is heavy on
battery life if intensively used on a laptop.

On a Mac the Paraview application will probably have been put in the Applications directory during
the install procedure, and it can be run from there.

No information available about how to run Paraview in Windows.

===Starting up a serial visualisation session===

If you don't require the parallel capabilities of paraview just run it from the command line or from your applications folder and you should have the same functionality as you would with a parallel instance, just less capacity. You can skip directly to the data loading section, ignoring the extra work to set up the parallel back-end.

===Starting up a parallel visualisation session===

You'll need to have both the paraview program and the pvserver program available to run a parallel visualisation, as well as a working mpiexec to run the pvserver. Check they're all available to you before you start; an easy way to check they're on your path is to run:

 which pvserver
 which paraview
 which mpiexec

which should return something like:

 $ which pvserver
 /usr/bin/pvserver
 $ which paraview
 /usr/bin/paraview
 $ which mpiexec
 /usr/bin/mpiexec
 $

Now start up your paraview session, and once you have the main window click on the server connection button, which looks like two computers connected by a line with a green dot on it:


[[Image:paraviewconnectbutton.jpg]]

You'll now have a window which allows you to choose a server, but you won't have any servers defined yet:

[[Image:paraviewchooseserver.jpg]]

click 'add server', and you'll get a new configure server window which you need to fill in as follows:

[[Image:paraviewconfigureserverwindow.jpg]]

now click on 'configure', and you'll have a second configuration window which you need to set as follows, entering the command to run pvserver:

[[Image:paraviewconfigureserverwindow2.jpg]]

Note that if pvserver is NOT on your path then you will need to give the full path to pvserver rather than just 'pvserver'. Also note that you can change the '2' to be the number of cores you want to run the parallel visualisation across on your machine. Now click on 'save' and you will be back to the 'choose server' window, with a server 'localhost' defined:

[[Image:paraviewchooseserver2.jpg]]

Click on 'connect' and pserver should run and connect. If there are any problems you'll get an output window telling you what went wrong.

===What are the strange windows with random patterns in?===

This is documented for running a parallel visualisation across the cores of your local system, using your graphics hardware for the rendering. It results in one X-window per pserver process being opened, which you can push to the back behind your paraview window. Don't close them, or pserver will fail!

==Reading in data==

===Opening files===

Paraview will natively handle the majority of datafiles that you will generate in the process of your work. To load in a new data file, access the 'File' menu and choose 'Open', then select the file you wish to load and click 'OK'. Single files should appear in the file list immediately, but where a directory contains a time-series of files they will often be condensed into a single entry in the paraview file listing with an arrow to the left of the entry. Clicking on the arrow expands the time series to allow you to access individual files, whilst clicking on the series' entry (the generic name, with a '..' before the file type) will select the whole time-series for loading.

[[Image:Paraview-filedialogue-timeseries.jpg]]

===Reading in fields===

So you have opened a file and an entry for it has appeared in the ’Pipeline Browser’ window, gener-
ally upper-left of your Paraview session. At this point the file is open but not read, an intermediate
state which allows you to select how much of the file should be read into memory. This is very im-
portant to be careful of where large files are concerned, as reading all fifty fields on a twenty five
million node mesh could be prejudicial to the stability of the computer.

[[Image:Paraview-subwindows.jpg]]

With the newly opened file highlighted in the Pipeline Browser, the Object Inspector window will show a list of available fields to be read. You can either select/deselect these individually, or select/deselect as a whole by using the tickbox above-left of the list. Once you have selected the fields you wish to read in, click on 'Apply' in the Object Inspector.

==Basic visualisation==

Having loaded in some data you may wish to examine it to check it is what you think it is. With the file highlighted in the pipeline browser you can look at aspects of the data by changing the drop-down menu entry selected in the 'Active Variable Controls' and 'Representation' toolbars. If either are not present you can re-enable them in the 'View' then 'Toolbars' menu. One drop-down menu should allow you to alter the colour of the visualised mesh from a default solid colour to either colour representations of properties of the mesh or colour representations of fields loaded in and defined for the mesh.

For the representation menu, 'points', 'wireframe', 'outline', 'surface', and 'surface with edges' should be familiar concepts to Mayavi users. However, 'volume' may not be. 'Volume' displays the mesh as a partially-transparent cloud of points which can be very useful to denote the extent and fields of the mesh within a domain whilst primarily visualising another field or a specific cut.

Controls for manipulating the object within the view window are the same as for the majority of visualisation packages - left click to turn the object, right click or use the mouse wheel to zoom, centre-click to drag the object. A useful trick after manipulating the object is to return to the Object Inspector's 'Display' page and use the 'Zoom to data' button to return the view zoom to a whole-object value. The 'Camera Controls' toolbar, as in Mayavi, allows you to reset the view to up or down an axis, but new to Mayavi users may be the three extra buttons which allow you to define a different rotation centre around which your mesh is rotated when you move it, and the subsequent ability to re-centre the rotation automatically around the centre of your mesh.

===Stretching along an axis===

In many cases you may have data which has a very high aspect ratio in the original data that hinders interpretative visualisation, and want to scale the data along one axis. This is very simple to do on the x, y, and z axes within paraview by selecting the 'Display' tab in the 'Object Inspector' frame and scrolling down to the end of the frame where you'll find a 'Transformation' section:

[[Image:Paraview-rescaling-view.jpg]]

Of interest here is the row labelled 'Scale' which gives scaling factors for, in turn, the X, Y, and Z directions. Change the values in these boxes to rescale your data.

Note that if you have set up a pipeline of actions (loading a file, taking a slice, contouring the slice, etc) and you change the scaling on one object in the pipeline you will find that the other objects in the pipeline look out of scale and you have to change the scaling for each one in turn. If you find a good way around this problem then please add it to this page of instructions!

Additionally, there appears to be a bug when using the GL 'volume' rendering for a dataset where the scaling is not honoured. In this case, switching to something like near-transparent wireframe coloured by your field of interest may be the best option.

===Changing Opacity===

You may want to be able to see multiple elements in the pipeline but have most of them sufficiently transparent that you can see through them to the main element of interest. To do this, reset the opacity of your object from the 'Style' panel part way down the 'Object Inspector' frame:

[[Image:Paraview-opacity.jpg]]

Change the 'Opacity' value between 0 (transparent) and 1 (opaque) until it looks right to you.

===Filters===

Paraview offers a wide range of filters which can be applied to active data objects. Upon selection of a
filter, the user is asked to accept the usage of the filter, which is then directly applied to the previously
highlighted data object in the pipeline browser. During usage, the filter parameters can be adjusted in
its property sheet, again located immediately below the pipeline browser. Display settings can thus
be improved and useful information on the filter characteristics are here presented in a user-friendly
way. Some of the most used filters are available on a separate ”filters toolbar” located immediately
above the pipeline browser.

The following table gives a very brief overview of some of the filters which are usually the most useful when
running a test case. For a more in-depth account on using filters and a summary on
the various display and 3D view properties supported by paraview, please refer to the online users
guide (available at [http://www.paraview.org/files/v1.6/ParaViewUsersGuide.PDF]) :

{| border="1"
|+ Some useful filters and their respective function when applied to a selected active data object.
! Filter name !! Main function 
|-
! CONNECTIVITY
| Extract the largest ”connected region” in the mesh data set.
|-
! TRIANGULATE
| Change the polygons in a mesh to triangles.
|-
! DECIMATE
| Reduce the number of triangles in a triangle mesh, keeping a good approximation - this needs to be applied on top of TRIANGULATE.
|-
! QUADRIC CLUSTERING
| See DECIMATE, but here the topology is affected.
|-
! FEATURE EDGES
| Extract special edge types from the mesh input polygonal data.
|-
! LINEAR EXTRUSION
| Create solid objects from 2D polygonal meshes.
|-
! MASK POINTS
| Render vertices only (not points).
|-
! SHRINK
| Disconnect the cells from one another.
|-
! SMOOTH
| Laplacially smooth down the mesh, ”relaxing” it, i.e. make the cell shapes nicer and distribute vertices more evenly.
|-
! STREAM TRACER
| Generate stream traces in a vector field starting from a set of ”seed points”.
|-
|}

==The python state type==
In paraview 3.10 the ability to save a state in python is nice and easy. The file can then be edited and run from the command line. This is useful if, for example, you would like to create a batch of pngs or use the same state for lots of different files. Here are a couple of the basics.

===Getting the python state===
* Open paraview.
* Read in the data, change the view settings etc until you have the scene you want.
* Go to File -> Save State which opens a GUI.
* In drop down menu 'Files of type' select Python state file (*.py).
* Give the file a name and save. This will produce a python file that can be edited.

===Some useful commands used in the python state=== 
Most of these commands will already be in place when the python state file is generated and correspond to actions made when setting up the state in the paraview GUI. Others, such as saving the output to another file (e.g. a png) have to be inserted after.

* To save a file you need to use <i> WriteImage</i> e.g. <i>RenderView1.WriteImage('"nameofimage.png", "vtkPNGWriter", 5)</i>
* To change the camera position and zoom use <i>CameraPosition(x,y,zoom) </i> e.g. <i>RenderView1.CameraPosition = [0.1, 0.1, 1.5]</i>
* <i>XMLUnstructuredGridReader()</i> is what reads in the file. Here you can change things such as the file being read in or which fields are read.
* <i>GetLookupTableForArray()</i> is what looks up the fields in the file/ here you can change things such as the minimum and maximum or the colour bar

===Running from the command line===
The python state file (e.g. statefile.py) can be run from the command line using
  pvpython statefile.py

===Loading in paraview===
To load a python state file in paraview go to Tools -> Python Shell. In the python shell that opens there is a 'Run Script' button. Click on this and select the python state file to load.

==Online Documentation==
http://paraviewgeo.mirarco.org is a paraview port specifically designed for geoscientific projects. Their User Guide is very useful also for paraview users.

=Troubleshooting=

==Warning: Application asked to unregister timer==

This is a [https://bugreports.qt-project.org/browse/QTBUG-16558 bug] in Qt 4.7, which has been fixed in Oneiric.

'''Solution:''' Install the Qt4 packages from oneiric (works fine on natty):

Add the oneiric package repository
 cat | sudo tee /etc/apt/sources.list.d/oneiric.list
 deb http://gb.archive.ubuntu.com/ubuntu/ oneiric main restricted universe multiverse
 deb-src http://gb.archive.ubuntu.com/ubuntu/ oneiric main restricted universe multiverse
Configure apt not to install oneiric packages by default
 cat | sudo tee /etc/apt/preferences.d/oneiric
 Package: *
 Pin: release n=oneiric
 Pin-Priority: 50
Update the package libraries
 wajig update
Install Qt4 from oneiric
 wajig installs -t oneiric libqtgui4

[[Category:Visualisation|Paraview]]
[[Category:Fluidity]]
