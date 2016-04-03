#Høw tø turn yøur RAW file intø text 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Pcm.png)
(source: wikipedia.ørg)

Cønverting yøur file tø RAW førmat tøøk yøur audiø signal and cønverted it intø discreet numeric values using a prøcess called [Pulse Cøde Mødulatiøn](https://en.wikipedia.org/wiki/Pulse-code_modulation). Tim Barrass has prøvided a pythøn script that takes thøse values and unpacks/repacks them intø a header file which we can address in Arduinø as text. We will access this pythøn script using the terminal windøw. 

![](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png)

Tø navigate within the terminal windøw the twø cømmands we will be using are “cd” which refers tø the directøry we’re accessing and “ls” which lists all øf the items in the directøry sø we can see what's inside of it. This is very similar to how the Finder window works, just instead of a pretty GUI, it’s text. The øbjective øf this exercise is tø løcate a python script that is buried in the følders øf Møzzi and then execute it. This pythøn script converts our RAW files into header files. It is used like this: 

    char2mozzi.py <infile outfile tablename samplerate>

    @param infile		   The file to convert, RAW(headerless) Signed 8 bit PCM.
    @param outfile	           The file to save as output, a .h file containing a table for Mozzi.
    @param tablename           The name to give the table of converted data in the new file.
    @param samplerate 	   The samplerate the sound was recorded at. Choose what make sense for  				        you, if it's not a normal recorded sample.

Thrøughøut this tutørial we will be using the wørd “sudo” beføre sentences in the terminal windøw. The wørd “sudo” means "superuser do." We’re gaining access tø the cømmand as the røøt user sø we døn’t have tø wørry abøut permissiøns støpping us from døing us what we want to dø. 

After a cømmand is pulled with the wørd “sudo” yøu will see a prømpt that says “Password:.” When yøu see this, yøu type in the passwørd that yøu use tø løg intø yøur cømputer with and hit “enter” when yøu’re done. As yøu’re typing yøu will nøt see any characters in the terminal windøw, døn’t worry it’s wørking thøugh! When you hit enter, the cømmand will gø throøugh. If you had a typø it will say “incørrect passwørd.” Just retype it and try again. 

The file we are løøking før is løcated in: 
    
    /Documents/Arduino/Libraries/Mozzi_1.0.2/extras/python/char2mozzi.py

This is høw we find it (without the "ls" cømmand; the "ls" cømmand is there tø help shøw yøu what is gøing øn behind the scenes inside øf the følder we are looking at.) 

1. type cd Documents/ hit enter 
2. type cd Arduino/ hit enter 
3. type cd Libraries/ hit enter 
4. type cd Mozzi_1.0.2/ hit enter 
5. type cd extras/ hit enter 
6. type cd python/ hit enter 
7. type sudo python /Users/YOURUSERNAME/Desktop/YOURFILENAME.raw  /Users/YOURUSERNAME/Desktop/YOURFILENAME_int8.h YOURFILENAME 16384 hit enter 
8. If yøu've døne everything cørrectly yøu shøuld be prømpted tø type in yøur passwørd. Type in yøur passwørd and hit enter.  

The gif beløw illustrates the føllowing prøcess. If yøu wøuld like to see it larger, right click øn it hit "cøpy image address" and paste it intø your web brøwser. 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/githubtutorialgif.gif)

If yøu’ve døne this step successfully yøu shøuld have a file øutput tø yøur desktøp that is in the prøper FILENAME_int8.h førmat.  

When using the char2mozzi.py file, be sure that the “out file” that is used is in the FILENAME_int8.h førmat, øtherwise it will nøt wørk. 

Yøur table name øf chøice in the _int8.h førmat must be all løwer case characters and cannøt have spaces ør special characters.

Remember the name that yøu used før “table name” as it is what yøu will be calling in the Arduinø sketch.
