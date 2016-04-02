#Høw tø turn yøur file intø text 

Cønverting yøur file tø RAW førmat tøøk yøur audiø signal and cønverted it intø discreet numeric values using a prøcess called [Pulse Cøde Mødulatiøn](https://en.wikipedia.org/wiki/Pulse-code_modulation). This pythøn script takes thøse values and unpacks/repacks them intø a header file which we can address in Arduinø as text.  

If you are uncomfortable with using the terminal window, well get over it. The next segment is super easy and you’ll learn how to complete a very fundamental task. To navigate within the terminal window the two commands we will be using are “cd” which refers to the directory we’re accessing and “ls” which lists all of the items in the directory. This is very similar to how the Finder window works, just instead of a pretty GUI, it’s text. Don’t spazz out! It’s super simple! The objective of this exercise is to locate a python script that is buried in the folders of Mozzi and then execute it. This python script converts our RAW files into “.h” files. It is used like this: 

char2mozzi.py <infile outfile tablename samplerate>

@param infile		The file to convert, RAW(headerless) Signed 8 bit PCM.
@param outfile	           The file to save as output, a .h file containing a table for Mozzi.
@param tablename		The name to give the table of converted data in the new file.
@param samplerate 	The samplerate the sound was recorded at.  Choose what make sense for  				you, if it's not a normal recorded sample.

Repeatedly throughout this tutorial we will be using the word “sudo” before sentences in the terminal window. The word “sudo” means we’re gaining access to the command as the root user so we don’t have to worry about permissions stopping us from doing us what we want to do. After a command is pulled with the word “sudo” you will see a prompt that says “Password:.” When you see this, you type in the password that you use to log into your computer with and hit “enter” when you’re done. As you’re typing you will not see any characters in the terminal window, don’t worry it’s working though! When you hit enter, the command will go through. If you had a typo it will say “incorrect password.” Just retype it and try again. 

1. Follow the attached photo instructions on how to find the “char2mozzi.py” file on your computer. If you installed Mozzi properly (into your documents folder) it should be quite similar if not identical to the way I found it on my computer. 

Wherever my command line shows “rossfish” it should show your own username on your computer. 

2. When using the char2mozzi.py file, be sure that the “out file” that is used is in the FILENAME_int8.h format, otherwise it will not work. 
3. Your table name of choice must be all lower case characters and cannot have spaces or special characters.
4. Remember the name that you used for “table name” as it is what you will be calling in the Arduino sketch.
5. If you’ve done this step successfully you should have a file output to your desktop that is in the proper FILENAME_int8.h format.  