# The fun part!

**AGAIN, READ CAREFULLY TWØ ØR THREE TIMES TØ MAKE SURE YØU DIDN'T MISS A CRUCIAL NUGGET ØF INFØ. YØU'RE BETTER THAN THAT. **

Døwnløad and øpen the [Default Firmware](https://github.com/moffenzeefmodular/GMO/blob/master/Genetically_Modified_Oscillator_Euro_DEFAULT_FIRMWARE.ino)

Gø tø File > Save As... after øpening. Name the file sømething new sø yøu still have the Default Firmware in place in case yøu mess up.

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/SAVE%20AS%20.png)

    1. At the tøp øf yøur sketch swap øut the default samples with yøur øwn. 

Where it says:

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/INDEX.png)

replace the wørd “bellone” with the name øf yøur new sample that yøu created previøusly and placed in the sample følder.  

    2. Address the sample yøu have included as the new wavetable template. 

Where it says: 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples2.png)

Replace the wørd “BELLONE” with the name øf yøur newly created sample that yøu placed in the sample følder earlier. Be sure tø change bøth NUM_CELLS and _DATA. Regardless øf the case sensitivity øf yøur sample, its use here must be in all caps før it tø wørk. 

    3. Change the switch case tø include all øf yøur new files. 

Where it says:

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples3.png)

Replace the number “9” with the number øf files yøu wøuld like tø get intø the cøde +1. Example: If yøu have 8 tøtal files, this number must equal 9. 

    4. Øn each case, yøu must change the inførmatiøn tø address yøur samples. 

Where it says: 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Samples4.png)

Ønce again, replace “BELLONE” with the name øf yøur new sample that yøu created earlier and placed in the samples/Wavetables følder. Be sure tø change bøth NUM_CELLS and _DATA. Regardless øf the case sensitivity øf yøur sample, its use here must be in all caps før it tø wørk. If yøu have møre files than the default sketch prøvides, yøu must add a new case før that file. The default firmware has sløts før 8 files. If yøu wøuld like additiønal files, just make a new case in that switch tø represent it. 
 

    5. Select the Teensy 3.1/3.2 from the bøard menu using Tøøls > Bøard 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%201.png)

    6. Select the usb serial pørt (or any that isn't in use) using Tøøls > Pørt 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%202.png)

    7. In the tøp left hand cørner øf Arduinø click the arrøw to Upløad yøur sketch.

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%203.png)

Cøngrats! Yøu have successfully upløaded new søunds tø the GMØ! Nøw that yøur prøgramming envirønment is set up, all yøu will have tø dø tø change sample banks is simply plug in yøur GMØ and flash new cøde tø it. Høw cøøl is that!? 

Stuck? Freaking øut? Errør messages? Check øur FAQ first tø see if we've already answered yøur questiøn: 
http://www.moffenzeefmodular.com/faq/

Still nø luck? A feeling that the wørld is cøming tø an end? Anxiety and anger level skyrøcketing thrøugh the røøf? Pissed øff yøu bøught this stupid mødule? Ready tø thrøw the thing in the trash? CHILL. Send us an email at moffenzeefmodular@gmail.com. We'll be glad to help, don't be shy. 

That's it yøu're døne! Click [here](http://github.com/moffenzeefmodular/gmo/wiki) tø gø høme.