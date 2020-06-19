# GUI Overview

This page goes into detail about the most important parts of the UI and how to use them.

## Home

<img src="https://raw.githubusercontent.com/martymcmodding/ReShade-Guide/master/wiki-images/gui/home.png"
 width="600"/>

This is the, well, home tab on the GUI and here is where most of your tweaking is going on. 

The top part **(1)** shows you all available techniques **(2)**. A technique is one contained group of shaders that does a singular thing, e.g. adjust saturation, apply bloom, turn the image red or such. Most effect files (.fx) contain only one technique but there are some rare effects that have multiple techniques. For brevity, just assume that a technique = a graphical effect to apply.

The bottom part **(3)** shows you a list of all control knobs for each _enabled_ technique. In the example picture, Advanced CRT is enabled, hence the control knobs for this effect show up at the bottom. 

**A ReShade preset is comprised of the list of activated techniques, their order and the settings of their control knobs.**



