#The fun part!

Download and open the [Default Firmware](https://github.com/moffenzeefmodular/GMO/blob/master/Genetically_Modified_Oscillator_Euro_DEFAULT_FIRMWARE.ino)

Do a File > Save as after opening. Name it something different so you still have the Default Firmware in case you mess up.

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/SAVE%20AS%20.png)

    1. At the top of your sketch swap out the default samples with your own. 
Where it says:

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples1.png)

Replace the word “bellone” with the name of your new sample that you created previously and placed in the sample folder.  

    2. Address the sample you have included as the new wavetable template. 
Where it says: 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples2.png)

    Replace the word “BELLONE” with the name of your new sample that you created previously and placed in the     sample folder. Be sure to change both NUM_CELLS and _DATA. Regardless of the case sensitivity of your sample, your sample must be in all caps for it to work. 

    3. Change the switch case to include all of your new files. 
Where it says:

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples3.png)

    Replace the number “9” with the number of files you would like to get into the code +1. Example: If you have 8 total files, this number must equal 9. 

    4. On each case you must change the information to address your samples. 
Where it says: 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples4.png)

    replace “BELLONE” with the name of your new sample that you created previously and placed in the sample folder. If you have more files than the default sketch provides, you must add a new case for that file. The default firmware has slots for 8 files. If you would like a subsequent file just make a new case in that switch to represent it.  

    5. Select the Teensy 3.1/3.2 from the board menu using Tools > Board 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%201.png)

    6. Select the usb serial port (or any that isn't in use) using Tools > Port 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%202.png)

    7. In the tøp left hand cørner øf Arduinø click the arrøw to Upløad yøur sketch.

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%203.png)

    Cøngrats! Yøu have successfully upløaded new søunds tø the GMØ! Nøw that yøur prøgramming envirønment is setup, all yøu will have tø dø tø change sample banks is simply plug in yøur GMØ and flash new cøde tø it. Høw cøøl is that!?  
