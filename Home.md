Welcome to the pcb2gcode wiki!

Let me use this page for on-going notes!

# Latest:
The drilling and routing looks fine.
I finally figured out an optimum sequence.
Masso has a tendency to go back to the previous coordinate after a tool change, but not sure what I can do.


# Outstanding major
1. Contour routing
2. Add a wxPython UI for the KiCAD plugin, so the settings can be managed from KiCAD in the same way the excellent eagle pcb2gcode use to do.
2. Milling? - One day maybe if people show sufficient interest

# Outstanding minor
1. Validate that angle oblong holes a drilled correctly!

# Notes:

## Contour routing
Oh my! I had no idea this was going to be so complex!
The contour is of the layer: Edge.Cuts
Access to this layer 'Drawing' objects is done through BOARD.GetDrawings()
For each Drawing - quick layer check and into a list.

Each drawing can be one off:
* Segment (A -> B)
* Circle (Centre, Radius)
* arc
* bezier (oh my!)
* poly -??
* rectangle 

These are created in some random order.
To find out, need to call d.SHAPE_T_asString
Then 'cast' to the correct type.

These shapes are 'disjointed' - so we need an algo to put it all together.
Once we have a solid (which I have yet to find out how). we can work out the inside from the outside.

**That's not all!**
If solid shapes intersect, we need to work out which one is in which one to apply some XOR logic.

Found this:
https://github.com/pcb2gcode/pcb2gcode/blob/master

I know - same name as mine!! Also, looking at it, we have a lot in common in terms of concepts, like the units or the rack or the tools...

Looks like Eyal has done the work here - and rather well. So I will shamelessly take a good look.
It is in C++ (no problem for me with over 20years of C++ under my belt) - so I will try to make Python like.

I may be in luck. Turns out, Eyal is using the Geos project, which takes care of building the goemetry and then works things out!
In python, pyGEOS exists as well as scikit-geometry which has a good documentation.

scikit is conda only. That sells it for pyGEOS which means I can really do the same as Eyal.

Step 1:
--------
Collect disjoints elements from KiCAD
=> Eularian Path and graph required. On it!


# wxPython addition
This should be required for the plugin integration. Since KiCAD is wxPython based, the plugin should follow suite.
It's not a bad choice neither - may be a bit old looking, but for that there is Qt, and Qt is not so open source (compared to wx).
Also, the plan is to write a schema converter to XRC file. This way, all schemas will create the configuration pages for
everything that could be configured.
Based on experience, it is very likely that at some point, this will break through some very specific requirement.
The idea is to allow adding meta data in the schema to guide the generator. So special cases could be handled using
special code.
It would be a shame not to use the schema, given how complete it is.
Also - I don't want to have to sync the schema and the GUI code. Using the schema, means the content can be reworked with no 