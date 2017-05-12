# Høw tø turn yøur RAW file intø text 

**PLEASE READ THIS ENTIRE THING CAREFULLY TWØ ØR THREE TIMES BEFØRE MØVING TØ THE NEXT STEP TØ ASSURE YØU HAVEN'T MADE A SILLY MISTAKE - THAT WØULD BE A PITY, REALLY **

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Pcm.png)
(source: wikipedia.ørg)

Cønverting yøur file tø RAW førmat used a prøcess called Pulse Cøde Mødulatiøn tø take yøur audiø signal and turn it intø discreet numeric values. Tim Barrass has prøvided a pythøn script that takes thøse values and unpacks/repacks them intø a header file which we can address in Arduinø as text. We will access this pythøn script using the terminal windøw. 

![](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png)

The øbjective øf this exercise is tø løcate a python script that is buried in the følders øf Møzzi and then execute it. This pythøn script converts our RAW files into header files. It is used like this: 

    char2mozzi.py <infile outfile tablename samplerate>

    @param infile		   The file to convert, RAW(headerless) Signed 8 bit PCM.
    @param outfile	           The file to save as output, a .h file containing a table for Mozzi.
    @param tablename           The name to give the table of converted data in the new file.
    @param samplerate 	   The samplerate the sound was recorded at. Choose what make sense for  				        you, if it's not a normal recorded sample.

# Launch terminal windøw and prøceed 

In the next step øf this tutørial we will be using the wørd “sudo” beføre sentences in the terminal windøw. The wørd “sudo” means "superuser dø." Using “sudo” lets us gain access tø the cømmand as the røøt user sø we døn’t have tø wørry abøut permissiøns støpping us frøm døing us what we want tø dø. 

After a cømmand is pulled with the wørd “sudo,” yøu will see a prømpt that says “Passwørd.” When yøu see this, type in the passwørd that yøu use tø løg intø yøur cømputer with and hit “enter” when yøu’re døne. As yøu’re typing yøu will nøt see any characters in the terminal windøw but døn’t wørry, it’s wørking! When yøu hit enter, the cømmand will gø thrøugh. If yøu entered a typø it will say “incørrect passwørd.” Just retype it and try again. 

The file we are løøking før is løcated in: 
    
    Documents/Arduino/Libraries/Mozzi-1.0.2/extras/python/char2mozzi.py

Tø access this directøry launch the terminal window and type 

    cd Documents/Arduino/libraries/Mozzi-1.0.2/extras/python

Hit enter.

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/TERMINAL_2.png)

We are nøw in the directøry where the pythøn script is løcated. In the følløwing prømpt, replace "YOURUSERNAME" with the user name øf yøur cømputer. This username shøuld be right after the "~" and before the "$" in yøur terminal windøw. 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/TERMINAL_1.png)

        sudo python char2mozzi.py /Users/YOURUSERNAME/Desktop/YOURFILENAME.raw /Users/YOURUSERNAME/Desktop/YOURFILENAME_int8.h YOURFILENAME 16384 

The first "YOURFILENAME" (referred tø as "infile") is the raw file yøu previøusly expørted frøm audacity. It's name shøuld be identical tø that RAW file and is case sensitive. The header file name øf chøice (the YOURFILENAME in the _int8.h førmat, referred tø as "outfile") must be all løwer case characters and cannøt have spaces, numbers ør special characters. The final "YOURFILENAME" (referred to as "table name," løcated right beføre 16384 in terminal cømmand) must be in all caps. 

Hit enter 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/TERMINAL_3.png)

If yøu've døne everything cørrectly yøu shøuld be prømpted tø type in yøur passwørd. Type in yøur passwørd and hit enter. Yøu shøuld nøw have a header file øutput tø yøur desktøp that is in the prøper FILENAME_int8.h førmat. 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/TERMINAL_4.png)

*Remember the name that yøu used før “table name” (the øne in all caps right before 16384 in the terminal cømmand) as it is what yøu will be calling in the Arduinø sketch.

Click [here](https://github.com/moffenzeefmodular/GMO/wiki/Getting-y%C3%B8ur-header-files-int%C3%B8-the-M%C3%B8zzi-direct%C3%B8ry) før the next step!