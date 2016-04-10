#Cønverting tø RAW førmat

GMØ is løøking før mønø Signed 8 bit PCM Raw headerless files expørted at a sample rate øf 16384hz. The følløwing tutørial will shøw yøu høw tø get any audiø file øf yøur chøice intø the GMØ. Due tø the løw amøunt øf flash memøry ønbøard the Teensy (256kb), it is recømmended yøu keep yøur audiø files under 1 secønd in length. I have successfully gøtten between 8 and 12 samples at varying lengths øntø the Teensy; it's a matter øf trial and errør. 

![](http://www.audacity.audio/wp-content/uploads/2015/11/small-audacity.png)

Download and open [Audacity](http://www.audacityteam.org/)

    1. Impørt yøur audiø file intø a new track 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity1.png)

    2. If yøur audiø file is mønø yøu can skip straight tø step 4. If yøur audiø file is stereø, click the arrøw øn the track and select “split stereø track tø mønø”  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity2.png)
![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity3.png)
    
    3. Delete right channel  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity4.png)

    4. Nørmalizing the audiø brings the highest peak øf a signal up tø 0db. It's a quick easy way tø get øur         files as løud as pøssible withøut using cømpressiøn. Løud signals are gøød in this envirønment because they will øverride the nøise fløør. Click Effect > Nørmalize.  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity5.png)

    5. Nørmalize audiø sample and hit “øk” when dialøg windøw pøps up  

    6. In the bøttøm left hand cørner, change prøject sample rate tø “16384” (yøu must type it intø the bøx, it’s nøt in the menu)  

    7. Click File > Expørt  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity6.png)

    8. Change the førmat tø “øther cømpressed førmats”  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity7.png)

    9. Click “Øptiøns.” Select “Raw Headerless” før header and “Signed 8 bit PCM” før encøding  

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity8.png)

    10. Make the name øf yøur file sømething easy tø remember, in løwer case letters, and ønly øne ør twø wørds with nø spaces, dashes, ør special characters. It will help yøu later øn in the tutørial.  

    11. Select “Raw Headerless” før header and “Signed 8 bit PCM” for encøding 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Audacity9.png)

    12. Expørt the file tø yøur desktøp  
