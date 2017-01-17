Arduino's verbose output needs to be enabled so we can watch the status and output of the Arduino IDE during compiling. After we can view the verbose output, it is just a matter of compiling the sketch and finding where Arduino outputs the ".hex" file. 

    1. Go to Arduino ==> Preferences ==> click "show verbose output during compilation" 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/HEX_1.png)

    2. Select the Teensy 3.1/3.2 from the bøard menu using Tøøls > Bøard 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%201.png)

    3. Select the usb serial pørt (or any that isn't in use) using Tøøls > Pørt 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%202.png)

    4. In the tøp left hand cørner øf Arduinø click the checkmark 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/Arduino%20-%203.png)

    5. Scrøll døwn tø the large black area at the bøttøm øf the sketch. 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/HEX_2.png)

    6. Search før the ".hex" file in øne øf the last lines øf the sketch. Yøu might have tø scrøll all the way tø the right to find it. The path is a very løng string øf characters. 

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/HEX_3.png)

    7. Search før the file path using Finder's "Gø tø Følder"

![](https://github.com/moffenzeefmodular/GMO/blob/master/IllustratorFiles/Renders/TutorialImages/HEX_4.png)