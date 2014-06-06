## The Stat File

The stat file contains diagnostics such as the max, min L2 norm and integral values of the fields. The information in the .stat file can be read into python with stat parser. It may be useful to use the interactive ipython shell when you first do this. To read in the information, type:

    import fluidity_tools
    stat = fluidity_tools.stat_parser("filename.stat")

You can find out which fields are contained in a state Fluid via:

    stat["Fluid"].keys()

You can type

    stat["Fluid"]["Velocity%magnitude"]

where Velocity%magnitude is one of the keys obtained above. This obtains all the values saved for velocity magnitude (usually max, min, L2 norm and integral). You can then select one of these:

    stat["Fluid"]["Velocity%magnitude"]["max"]

The “max” statistics of a field “Velocity%magnitude” in this state can be plotted via the following python script:

    from matplotlib import pylab
    time = stat["ElapsedTime"]["value"] 
    max_speed = stat["Fluid"]["Velocity%magnitude"]["max"]
    pylab.plot(time, max_speed)
    pylab.xlabel("Time")
    pylab.ylabel("Max Speed")
    pylab.show()

Another example of a script that plots multiple values from different directories:

    import pylab
    import Numeric
    import fluidity_tools
    from numpy import shape
    labels=["200km 1:1000","20km 1:100","2km 1:10", "200m 1:1" ]
    dirs=["x-200km","x-20km", "x-2km", "x-200m"]
    for i in range (0,4):
        stat = fluidity_tools.stat_parser("../../"+(dirs[i])+"/unstruc-test/avlesen-diagnostic.steady_state")
        w=stat["BoussinesqFluid"]["Velocity%3"]
        t=stat["ElapsedTime"]
        print "error in w for 200km", w["error"][len(w["error"])-1]
        pylab.plot(t["value"],Numeric.log(w["error"]),label=labels[i])
    pylab.ylabel("log (error in w)")
    pylab.legend()
    pylab.savefig("log_graph.png")
    pylab.show() 

## statplot

Statplot is a python function in the tools directory. To use it type:

    {FLUIDITY PATH}/tools/statplot file.stat

This allows you to plot the quantities saved in the stat file. Simply choose the quantities you wish to plot from the drop down menu.

![Statplot example](http://fluidityproject.github.io/images/Statplot_eg.png)