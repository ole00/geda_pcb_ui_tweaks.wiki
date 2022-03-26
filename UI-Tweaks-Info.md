## Here is the list of UI tweaks for gEDA PCB

The goal of these changes are to improve UI aspects of the gEDA PCB 
software. I'm aware that the word 'improvement' is relative and subjective.
Certain changes can be viewed as an improvement by one person and viewed
as a disaster by another person. I try to organise these changes to 
be easy to cherry pick or even to be mainlined if desirable.

### Dynamic grid thickness
The reason for making this change is that grid marks are important for me
because they help me to place elements on the pcb layers evenly. I prefer 
the grid to be visible in most of the combinations of zoom and grid density. 
Previously the grid was always rendered by a dot of a single pixel size. 
That is more or less OK on low DPI screens where 1 pixel is well defined 
(low screen resolution and a big screen of 25" and more). However on hi-dpi
screen (4k resolution, and smaller screen size ~ 15") the single grid
dot is practically invisible. This change dynamically modifies the
grid dot size between 1 to 4 pixels based on the density of the grid.

![grid thickness](https://github.com/ole00/geda_pcb_ui_tweaks/blob/ole-20200711-top_toolbar/fork_info/grid_diff.png)

### Thickness of the element under cross-hair
This is a similar change that addresses the line thickness of elements
that are being placed on the pcb layer. Previously the line thickness
was set as 1, which made it difficult to work with on hi-dpi screens.
This change modifies the line thickness so that the visibility 
of placed elements (lines, vias etc.) is improved.   
   
![cross-hair elements](https://github.com/ole00/geda_pcb_ui_tweaks/blob/ole-20200711-top_toolbar/fork_info/cross_diff.png)

### Toggle polygon visibility
Polygons are important to define copper island areas for various purposes.
I found that having them visible in the editor cluttered the design for me and 
some operations were harder to do, for example selecting and moving track lines
instead moved the underlying polygon etc. I coped with it by shuffling polygons
to other layer and then putting them back, but that was not ideal. This change
simply allows to hide and show all the polygons.

![toggle polygon visibility](https://github.com/ole00/geda_pcb_ui_tweaks/blob/ole-20200711-top_toolbar/fork_info/poly_toggle.png)

### Top toolbar
The toolbar area on the gEDA PCB window is completely empty. I think that's a wasted space.
Although many important functions do have key short-cuts, I find some of them clunky. Usually
when working with PCB, I don't want to glance at the keyboard to find appropriate key-stroke:
for example 'G' and 'Shift + G' to change grid size is particularly unusable for me. This
change adds a toolbar on the top of the screen and fill it with buttons for some of the
functions I find useful: grid size change, polygon toggling, pin and text size change. The 
contents of the toolbar is currently hard-coded, ideally the user should be able to populate
the toolbar with the icons/functions (s)he uses the most. Let's leave that for another change.

Update 2020/07/26 : The toolbar was updated to better support alternative screen modes. It is also
disabled by default, so you have to enable it in the Settings dialog (on the first page
under "Enables" group) if you want to use it.

![top toolbar](https://github.com/ole00/geda_pcb_ui_tweaks/blob/ole-20200711-top_toolbar/fork_info/top_toolbar.png)  

### Save selection as footprint
For me, the footprint creation in PCB was overly complicated. I do not do my footprints
often and when I do make them I find I forgot all the steps required. So, I've added
a new option to save a footprint from a selection. Basically to create a footprint
you can now draw the footprint in PCB (use regular line instead of a pad, and via instead of a pin) 
then select all items with a mouse and use "Select->Save selection as footprint" menu option.

![save footprint](https://github.com/ole00/geda_pcb_ui_tweaks/blob/ole-20200711-top_toolbar/fork_info/save_selection_as_footprint.png)  
