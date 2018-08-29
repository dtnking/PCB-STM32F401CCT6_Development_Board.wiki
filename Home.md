Welcome to the PCB-STM32F401CCT6_Development_Board wiki!<br />
This is a project to design STM32F401CCT6 development board using KiCad.<br />
Things to remember:<br />
1. To generate oval drill hole, use zero trailing setting (drill file is generated using the new decimal point format, but some program does not understand that new format like PCB panelizer tool. Perhaps it understands, but there is bug in the program. So, by choosing the zero trailing suppression, it will be using the old format).<br />


When using Gerber Panelizer, to prevent the edge cut error (only happens when stacking all the project without breaktabs):<br />
1. after generated the gerber file (panelized), delete the GKO (GM1 if generated) which is the wrong generated edge cut file.<br />
2. place in the new gko file from [here](https://github.com/dtnking/PCB-OutlineLayer)<br />
3. Then, use the project to re-panelized along with the [outline](https://github.com/dtnking/PCB-OutlineLayer)<br />