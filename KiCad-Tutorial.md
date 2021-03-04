# Contents

1. [Introduction](#introduction)
1. [Workflow](#workflow)
1. [EESchema](#eeschema)
    1. [LibraryEditor](#library-editor)
    1. [CvPcb](#cvpcb)
1. [Pcbnew](#pcbnew)
    1. [Footprint Editor](#footprint-editor)
1. [Additional Resources](#additional-resources)

# Introduction
KiCad (pronounced "key-cad", or "kay-eye-cad") is a fully-integrated eCAD (electronic CAD) program. Using KiCad, one can create a schematic, generate a netlist, create a bill-of-materials (BOM), create footprints for parts, create whole board layouts, and generate and verify gerber files to be sent for manufacturing.

# Workflow
KiCad is a group of several associated programs, each standalone, and each with a specific purpose:

* EESchema - Used to create a schematic
* CvPcb - (Used to be a standalone program but is now launched from EESchema) Used to generate a netlist
* Pcbnew - Used in creating a board layout
* Gerbview - Used to view gerber files

A typical workflow is:
1. Create a project from the KiCad launcher
1. Create a schematic in EESchema 
    * This will include creating schematic symbols for devices not already in any library
1. Run CvPCB from EESchema to associate footprints with schematic symbols
1. Generate a netlist
    * A netlist defines what pins belong to what "nets". A "net" can be thought of as a bus. It is something all pins with the same name are connected to. For example, if all devices on a board shared the same 3.3V positive rail, all power pins would belong to the 3.3V net. Likewise, ALL grounds should belong to something like a GND net
1. Run Pcbnew to create your layout. This is why the netlist is so critical; it tells Pcbnew what physical pins must be physically connected. If two pins don't belong to the same net, Pcbnew will not allow you to connect them.
    * This will include creating footprints for devices not already in any library. DigiKey has a very large footprint library which can be accessed via their GitHub and added to KiCad's footprint library with its library wizard.
1. Generate gerber files and verify for manufacturing
    * Gerber files are the language of pcb manufacturing. Production houses can't deal with the myriad of different file formats from different eCAD packages and so chose to standardize on the gerber file.
    * Each layer of the board is represented by a different gerber file. Here layer means layer of manufacturing process, not layer of the board. E.g. There is a separate gerber file for top copper, top silk screen, top solder mask, bottom copper, bottom silk screen, bottom solder mask, etc.


# EESchema
Below is a picture of EESchema interface

![EESchema](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/EESchema.PNG)

EESchema is the program used for creating schematics. Schematics show what devices are present, how they are connected, what component values are, etc. They do not provide any kind of layout as they are strictly for detailing how devices are electrically connected. 

In EESchema, you will place schematic symbols (either existing or created by you) and wire them together. Let's look at an example of a simple LED circuit.

### Common keyboard shortcuts
Keyboard shortcuts are everything in KiCad and the quicker you learn them, the quicker you will become an effective user. In EESchema, you can press "?" to bring up a complete list.

* Add component - **a**
* Rotate        - **r**
* Move          - **m**
* Delete        - **Del**
* Edit          - **e**
* Begin wire    - **w**
* Pan           - **Hold Middle Mouse Button**

![Components](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/components.PNG)

Each of the components shown was placed using "a" to add the component, and "r" to rotate until it looked right. A common method employed by professionals to keep schematics clean is to have power nets at the top, grounds at the bottom, and signal flowing from left to right. In this example, we have no signal. 

We then need to connect our symbols. Hover over a pin and press "w" to begin a wire, then connect it to the next pin
.
![Wired Up](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/wired.PNG)

Now that all the components are all wired, we're basically done. However the resistor has no value. We placed a resistor but didn't define the resistance. Let's give it 10kOhm. Hover over the component and press "e" to bring up the property window. Ensure value is selected in the fields, and on the bottom right side, under "Field Value" enter "10K"

![Pin Properties](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/pin_properties.PNG)

So now the schematic is done, and we can "annotate" it. If you look at any of the values, you'll see their labeled "R?" or "D?". This does us no good if we need to refer to some specific component. Annotating enumerates each of the devices, so "R?" becomes "R1". To annotate, click this button![annotate button](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/annotate.PNG)

The default selections on the next window are fine, just click annotate. Now the schematic is complete and we can generate a netlist. First let's examine the process for creating a schematic symbol not already provided by KiCad.

## Library Editor
To launch the library editor, click this button. 
#TODO: Libeditor button

One of the more complicated parts of KiCad is library management. Different libraries contain different parts. There can be a library containing symbols for all parts from Texas Instruments, or a library just for the symbols you create for a project. Library management is different between EESchema and KiCad, and the steps below relate only to schematic symbol libraries.

After launching the library editor, the first step is to select the working library. If this component will be the first of a new library, this is unnecessary. Select a working library by clicking this button
![Library Icon](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/lib_icon.PNG)
and selecting the working library.

Next, We can add a new component. Lets create a symbol for the famous 555 timer. Create a new symbol by clicking this button![New Component](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/new_component.PNG)

We'll use the LM555 from Texas Instruments for reference, so we'll name the component "LM555". 

Chips are represented in schematics as rectangles with pins. To create a rectangle click the rectangle button on the right side toolbar. Clicking on two points defines the rectangle. *Note you can move the labels with "m".* Mouse over an edge and press "e" to bring up the properties window, and for "Fill Style", select fill background. This will color the rectangle tan. Now it's time to add the pins. 

![Tan Rectangle](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/tan_rectangle.PNG)

With schematic symbols, pins should be placed such that they make the schematic more clear, not so they match the pin locations on the package.

The table below is from the LM555 datasheet and lists all the pins of the chip.

![Pin Table](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/LM555pins.PNG)

We can add a pin by pressing "p". This brings up the pin properties window.

![Pin Properties](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/pin_properties.PNG)

Add each of the pins from the datasheet.

![LM555](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/lm555_component.PNG)

Let's add this component to a new library. Click the button that looks like a book to the left of the undo button (note it looks very similar to to select library button). Give this library a meaningful name and save it. Now that we've created the library, we have to add it to EESchema's list of libraries. In EESchema, on the menu bar, click "Preferences->Component Libraries". In the library window, on the right side, click "Add". Navigate to your new library, select it, then click ok. Now if we press "a" to add a component, we'll see our library and be able to choose our new component.

## CvPcb
CvPcb is the program used to associate footprints with schematic symbols. In general, schematic symbols do not correspond to any particular footprint. A manufacturer can implement the same part in a number of different footprints, so having a different schematic symbol for every footprint of every part isn't really feasible. However, when we design a board, we have specific footprints in mind. CvPcb is how we tell KiCad what physical footprints our schematic symbols represent. To run it, click this icon from EESchema. ![CvPcb Icon](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/cvpcb_icon.PNG)
Selecting footprints is straightforward. In the center, you click on the reference of the schematic symbol you'd like to associate a footprint with, then double-click the footprint from the list on the right. 

Continuing our simple LED example, we've selected a CR2032 coin cell battery holder, an 0805 LED footprint, and an 0805 resistor footprint. (*note: 0805 is very common SMD package. The numbers describe the size of the package in mils. In this case, 8 mil by 5 mil*)

![CvPcb](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/CvPcb.PNG)

We are now almost ready to start our layout. First we have to generate our netlist. Recall the netlist specifies which pins belong to which nets. To generate a netlist, simply click this button #TODO: Netlist button, click "Generate" in the following window, and finally save it in your project directory. Now we can launch Pcbnew either by clicking this button in EEschema ![Pcbnew](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/pcbnew.PNG), or by closing EESchema and clicking the same button from the KiCad launcher. 

# Pcbnew
Pcbnew is the program used to generate a physical layout that will ultimately be manufactured. This is the interface for Pcbnew.

![PcbNew Gui](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/pcbnew_gui.PNG)

The basic layout process is:

1. Read the netlist
1. Separate components (KiCad will import all the components on top of each other)
1. Do a general layout
1. Wire things together
1. Finalize layout
1. Make any "filled zones"
1. Generate Gerber and Drill Files

To explain each of these steps, we will continue our LED example from earlier.

### Reading the Netlist
Reading the netlist will populate the board with all the footprints selected earlier. If you created any of your own schematic symbols, they will not have a footprint and will need to be created manually, which we will cover in a later section. To read the netlist, click this button #TODO: Netlist button, then click "Read Current Netlist" in the following window. The default preferences are fine. This will import all footprints at the center of the drawing.

![Initial Import](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/initial_import.PNG)

### Separating components and General layout
To move a components, mouse over and press "m".
![Rat's Nest](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/rats_nest.PNG)
The grey lines we see are what are called the "rat's nest", which informs the designer which pins must ultimately be connected. For the sake of the example, we'll go ahead and put the coin cell on the bottom side of the board. To do this, mouse over the footprint, and press "e" to bring up the properties window. On the left of this window, you'll see a section labeled "Board side"; choose "Back". Now we can separate the footprints for the LED and current limiting resistor. 

Depending on the design, the board size might be determined in advance, or it could be determined during the layout process. Either way, to create a board outline, we select the "Edge.Cuts" layer from the layer selector on the right. 

![Edge Cuts Layer](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/edge_cuts_layer.PNG)

Graphic lines on this layer inform the board manufacturer where their machines will physically route out your board. To draw these graphic lines, click this button #TODO: graphic_line. This is what we've come up with for our example 

![Board Outline](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/board_outline.png)

### Wiring
To wire two pads together, click the wire icon on the right side. Click on a pad to start wiring, then finish the wire by clicking on another pad. (*note: you must make sure you are on the correct layer. E.g. if you are wiring together devices on the top layer, make sure you are on "F.Cu" for "Front Copper"*). Starting the wire will highlight all pads associated with this net. 

![Start Wire](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/start_wiring.PNG).

 ![Finish Wire](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/finished_wiring.PNG)

Now how do we get from the pads for the battery on the bottom of the board, and the pads for our LED and resistor on the top? Vias are copper plated holes for just this purpose. To create a via, start wiring on one side of the board, then press "pg-up" or "pg-down" to move to another layer (this creates the via) and finish wiring on the other side of the board. The different colors of the traces represent which layer of the board they're on. 

![Via](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/via.PNG)

***

#### Aside: Filled zones
Some boards have what are called "ground fills" or "power fills" which are large areas of copper that connect a large number of pins of the same net. Since everything is connected to ground, it makes sense for there to be one large area all grounds are connected to. 

Though it is unnecessary for our LED example, the process will be detailed here for explanatory purposes.

To create this filled zone, click this button ![Filled Zones Button](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/filled_zones.PNG). To specify the zone, we will draw a rectangle around the whole bottom of the board. When you first click, a window appears for you to choose which net the zone will be a part of and which layer the zone will be on. For us, we'll choose B.Cu for "Back Copper", and GND, our ground net. Then click "Ok", and finish drawing the zone by clicking on the four corners of the board, double clicking to finish. The hash marks indicate a filled zone has been defined, but not generated. 

![Filled Zone Before](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/filled_zone_before_fill.PNG)

To generate the filled zone, press "b". 

![Filled Zones After Fill](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/filled_zones_after_fill.PNG)

 We now see that our ground plane has been created on the bottom layer. 

***

It can be useful to use the 3D viewer to verify your design. To do so, from the menu bar select "View -> 3D Viewer" Some footprints have associated 3D models, though often they don't. Sadly, our battery holder does not.

![3D Viewer](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/3D_viewer.PNG)

The picture below shows our via coming from the positive terminal of the battery

![3D via](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/via_3d.PNG)

This picture shows how our filled zone avoided the 3V3 net on the bottom

![3D Filled Zone](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/filled_zone_3d.PNG)

### Generate Gerber and Drill Files
Gerber and drill files are what is sent to the fabrication house to create your board. To create them, click this button: ![Plot Button](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/plot_button.PNG)

On the left, we select the layers we would like to generate gerber files for. Typically you want gerbers for all your copper layers, all your silk screen layers, and all your solder mask layers. (Solder mask is what makes boards green...or red...or arduino blue...or whatever. The plots for these layers show what will be **removed** i.e. exposing the copper underneath). Click "Generate Drill File", then click "Plot". This will dump all these files to your project directory (or whatever directory you specify at the top. It is a good idea to put them in some sub folder).

Finally, you can view and verify your gerbers in GerbView by launching it from the KiCad launcher. From the menu bar, choose "File -> Load Gerber File". Navigate to your gerbers and select all of them (or if you'd like, you can verify layer by layer). 

Besides verifying your design in GerbView, it can be helpful to use OshPark's online preview to get an idea of what your board will look like. OshPark is a service that takes your design files and gets them manufactured for you. To use their viewer, simply navigate to [their website](https://oshpark.com) and drag in your .kicad_pcb file. This is also helpful because their automated tool will provide information such as manufacturing errors in your design. 

Here is what our example looks like 

![OshPark](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/oshpark.PNG)

## Footprint Editor
Often, a part we choose will not have a footprint already made in KiCad. In this case, we must create the footprint ourselves. As an example, let's imagine there were no battery holder footprints for our LED circuit from earlier. For this, we'll grab a random CR2032 battery holder from digikey and create a footprint for it. For this example, we're using the BK-913-ND. The most relevant portion of the data sheet will say something along the lines of "recommended pin layout" or "pcb layout" etc. It is a manufacturing drawing of where copper pads should be placed on a board in order to interface with the device. Here is the relevant section of our battery holder datasheet

![Battery Holder Datasheet](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/battery_footprint_datasheet.PNG)

We'll start creating our footprint by opening up the Footprint Editor. Click this button ![New footprint button](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/new_footprint.PNG) to create the new footprint and give it a name. Let's use BK-913-ND.

To start, move the name and reference designator out of the way by mousing over and pressing "m". Now we can start creating the pads. Looking back at the datasheet, we see that the ground pad (labeled "NEG. CONTACT PAD" is 3.96mm [160 mil] square, placed at the center. To add this pin, click the "add pin" button ![Add pin button](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/add_pin.PNG) and click the center to add the pin. This is nothing like the pin we want, so mouse over and press "e" to bring up the properties window

![Properties window](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/first_pin.PNG)

Make sure your window matches the figure. 

Now we can add the two holes/pins for the positive side of the battery. Click the add pin button again, and place a pin. (We will be editing the pin in the properties window, so don't worry about location or kind of pin just yet.) Mouse over this pin and press "e". The data sheet doesn't specify how far the hole is from the center, just how far from each other. We can simply divide this number by 2 to get 10.8mm or 425 mil. Change the pin properties to match the figure. Note the drill size is the actual size of the hole, while the "Size X" parameter is the diameter of the annular ring surrounding the drill hole. The size of the ring isn't specified by the datasheet, so we just used 2x the diameter of the drill hole. 

![Pin 1 properties](https://github.com/HRG-Lab/Huff-Research-Group/blob/master/Wiki_Pictures/KiCad_Tutorial/pin_1_properties.PNG)

You can then duplicate the pad by mousing over and pressing "CTRL-d" and placing...wherever because we need to exactly specify the location in the properties window. The only things that should change are the X and Y position. Make sure X is 0.425 in. and Y is 0 in.

With that, our footprint is done! Now we have to save it to a new library and import it in to Pcbnew. To save it to a new library, click this button #TODO: new lib button and save your footprint to your project directory. You can now close the footprint editor (You can exit without save because we just saved to a new library. KiCad is complaining because we weren't editing in a specific library and thus does not know that the footprint it has open has been saved in its working library). 

Now we have to add the library to KiCad from Pcbnew. This process is similar but different from adding symbol libraries in EESchema. To add our new library, from the menu bar navigate to "Preferences -> Footprint Libraries Wizard". Select "Files on my computer" and click next. Navigate to your newly created library (this will be a folder with the extension .pretty) and click next. The wizard should show the name of your library. Click next. Now the wizard asks whether you'd like to add the library to the global set of libraries or just to your project. Typically it's best to add only to your project so as not to pollute your installation. Click finish. 

Now your footprint is in KiCad!

# Additional Resources

* [Getting to Blinky](https://www.youtube.com/watch?v=JN_Y93RTdSo&list=PLy2022BX6Eso532xqrUxDT1u2p4VVsg-q) - This is a video walk-through of a slightly more complicated design that goes in to great detail
* [Importing / Exporting HFSS designs]() - #TODO: add link
* [Other KiCad Tutorials](http://kicad-pcb.org/help/tutorials/) - This is a list of tutorials published on the official KiCad  website.