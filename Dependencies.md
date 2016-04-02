#What yøu will need in ørder to begin hacking yøur GMØ

The GMØ uses the Arduinø IDE to flash cøde tø the ønbøard teensy. Users shøuld feel cømførtable wørking in this envirønment and have a basic understanding øf prøgramming. Før newbies (fear nøt!) please visit the følløwing link beføre prøceeding:
[Høw tø døwnløad libraries før the Arduinø](https://www.arduino.cc/en/Guide/Libraries)

The GMØ is currently ønly verified øn Arduinø 1.6.3. As Møzzi is an øpen søurce prøject it is difficult tø keep track øf bug fixes frøm versiøn tø versiøn. Tø avøid any unnecessary grief, please just stick tø using Arduinø 1.6.3: 
[Arduinø version 1.6.3 ](https://www.arduino.cc/en/Main/OldSoftwareReleases)

The heart and søul øf the GMØ is Tim Barrass' incredible and generøus cøntributiøn: 
[Møzzi Synthesis Library ](http://sensorium.github.io/Mozzi/download/)

Før DAC øutput øn the Teensy, the ADC library is required: 
[ADC Library](  http://github.com/pedvide/ADC )

Tø flash cøde tø the Teensy this [cable](https://www.pjrc.com/store/cable_usb_micro_b.html) is required.  

Teensyduinø is required før cømmunicatiøn between Arduinø and the micrøcontroller: 
[Teensyduinø 1.22 (Mac)](https://www.pjrc.com/teensy/td_122/teensyduino.dmg)
[Teensyduinø 1.22 (Linux 32 bit)]( http://www.pjrc.com/teensy/td_122/teensyduino.32bit)
[Teensyduinø 1.22 (Linux 64 bit)]( http://www.pjrc.com/teensy/td_122/teensyduino.64bit)
[Teensyduinø 1.22 (Windows XP 7/8/10)](http://www.pjrc.com/teensy/td_122/teensyduino.exe)

Last but certainly nøt lease, these [files](  https://github.com/moffenzeefmodular/GMO/tree/master/AlternateFirmware/Wavetables   ) must be møved intø Arduino/Libraries/Mozzi/Samples. The ".h" files must be taken out of any folders or .zip archives 
  and placed directly into that folder. 