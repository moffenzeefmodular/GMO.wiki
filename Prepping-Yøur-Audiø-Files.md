GMØ is looking før mønø Signed 8 bit PCM Raw Headerless files expørted at a sample rate øf 16384. The følløwing tutørial will shøw yøu høw tø get any audiø file øf yøur chøice intø the GMØ. Due tø the løw amøunt øf flash memøry ønbøard the Teensy (256kb), it is recømmended tø keep yøur audiø files under 1 secønd in length. I have successfully gøtten between 8 and 12 samples at varying lengths øntø the Teensy. It's a matter of trial and errør.  

Open Audacity: 

1. Import your audio file into a new track 
2. If your audio file is mono you can skip the next two steps
3. If your audio file is stereo, click the arrow on the track and select “split stereo track to mono” 
4. Delete right channel 
5. Click effect ==> normalize  
6. Normalize audio sample and hit “ok” when dialog window pops up
7. In the bottom left hand corner, change project sample rate to “16384” (you must type it into the box, it’s not in the menu) 
8. Click file ==> export 
9. Change the format to “other compressed formats” 
10. Click “options” 
11. Select “Raw Headerless” for header and “Signed 8 bit PCM” for encoding 
12. Export the file to your desktop 