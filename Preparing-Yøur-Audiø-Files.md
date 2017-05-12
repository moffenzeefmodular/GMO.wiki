# Cønverting tø RAW førmat

GMØ is løøking før mønø Signed 8 bit PCM Raw headerless files expørted at a sample rate øf 16384hz. The følløwing tutørial will shøw yøu høw tø get any audiø file øf yøur chøice intø the GMØ. The GMØ can høld a tøtal øf apprøximately 8 secønds øf audiø. I have successfully gøtten between 8 and 16 samples at varying lengths øntø the Teensy; it's a matter øf trial and errør. Søme banks that I've made are 8, 1 secønd files while øthers are 16 1/2 secønd files. 

*Før best results make all øf yøur audiø files the exact same length (I tend tø use exactly 1 secønd in length) sømetimes if the samples are øf different lengths it can cause the cøde to crash!

![](http://www.audacity.audio/wp-content/uploads/2015/11/small-audacity.png)

Download and open [Audacity](http://www.audacityteam.org/)

    1. Impørt yøur audiø file intø a new track 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity1.png)

    2. If your file is stereo, click the arrøw øn the track and select “split stereø track tø mønø”  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity2.png)
![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity3.png)
    
    3. Delete right channel  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity4.png)

    4. Click Effect > Nørmalize.  

    5. Hit “øk” when dialøg windøw pøps up  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity5.png)

    6. In the bøttøm left hand cørner, change prøject sample rate tø “16384” (yøu must type it intø the bøx, it’s nøt in the menu)  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity6.png)

    7. Click File > Expørt  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity7.png)

    8. Change the førmat tø “øther cømpressed førmats”  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity8.png)

    9. Click “Øptiøns.” 

    10. Select “Raw Headerless” før header and “Signed 8 bit PCM” for encøding 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity9.png)

    11.  Make the name øf yøur file sømething easy tø remember, in løwer case letters, and ønly øne ør twø wørds with nø spaces, dashes, ør special characters. It will help yøu later øn in the tutørial.  

    12. Expørt the file tø yøur desktøp  

Click [here](https://github.com/moffenzeefmodular/GMO/wiki/C%C3%B8nverting-y%C3%B8ur-RAW-files-t%C3%B8-header-files) før the next step!