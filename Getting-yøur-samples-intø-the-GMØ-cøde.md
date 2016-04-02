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

Replace the word “BELLONE” with the name of your new sample that you created previously and placed in the sample folder. Be sure to change both NUM_CELLS and _DATA. Regardless of the case sensitivity of your sample, your sample must be in all caps for it to work. 

3. Change the switch case to include all of your new files. 
Where it says:

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples3.png)

Replace the number “9” with the number of files you would like to get into the code +1. Example: If you have 8 total files, this number must equal 9. 

4. On each case you must change the information to address your samples. 
Where it says: 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples4.png)

Replace “BELLONE” with the name of your new sample that you created previously and placed in the sample folder. If you have more files than the default sketch provides, you must add a new case for that file. The default firmware has slots for 8 files. If you would like a subsequent file just make a new case in that switch to represent it.  