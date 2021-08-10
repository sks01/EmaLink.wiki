We all know that RileyLink has some weak points. What if you could eliminate or reduce those weak points? Maybe you can give your RileyLink a second life, at least as a backup. 
If you like the proposed ideas but don't have the tools or skills to implement them, just contact the EmaLink team and have them do the changes for you.

1. (easy, requires a CC Debugger and some hardware/software understanding) Use custom EmaLink firmware to reduce power use and increase battery life. Based on the testing done until now, you can expect 4.5days with AAPS and a  Medtronic pump, and 6.5days with Loop and a Medtronic pump. Using Loop with Omnipod Eros pods should give you more than 7 days of battery life. You can find the firmware files here: https://github.com/sks01/EmaLink/tree/master/firmware/RileyLink-custom
2. (good soldering skills and tools required) Change the DC-DC IC on the RileyLink PCB to increase even further battery lifetime. The original voltage converter regulates voltage to 3.3V. As both microcontrollers on RileyLink can run down to 1.9V, there is a lot of power wasted as heat. Changing the voltage converted with a similar one that regulates to 2.5V, significantly reduces the losses and allows better use of the lipo battery energy down to 3.0V (vs. ~3.5V with the original). Order a few LM3671MF-2.5 or ADP2108AUJZ-2.5-R7 from your favorite electronic components supplier and give it a try.
![DC-DC Converter](https://github.com/sks01/EmaLink/blob/master/pictures/DC_DC%20Regulator.png)
3. (complex: 3D printer needed, soldering skills and tools needed) Change the case to a fall-proof, splash-proof version; replace the battery with a smaller and lighter one; get rid of the battery connector to avoid contact issues. All these changes will result in a RileyLink that can survive falls, splashes and has a better communication range.
![Medtronic Case](https://github.com/sks01/EmaLink/blob/master/pictures/RileyLink%20Medtronic%20TPU%20case.png)
![Custom vs original](https://github.com/sks01/EmaLink/blob/master/pictures/RileyLink%20Medtronic%20side%20by%20side.png)
![Omnipod Case](https://github.com/sks01/EmaLink/blob/master/pictures/RileyLink%20Omnipod%20TPU%20case.png)
*  The case should be printed with TPU - see the 3D model here for RileyLink Medtronic https://www.tinkercad.com/things/fds6CPyvYbm and here for RileyLink Omnipod https://www.tinkercad.com/things/auLaPapd4iY. 
*  Unsoldering the battery connector may prove tricky, it has 4 solder pads and a hot-air station is recommended to remove it.
*  Use a 602530 (6mm x 25mm x 30mm) or smaller Lipo battery, with wires soldered directly to the connector pads 
![Battery soldering](https://github.com/sks01/EmaLink/blob/master/pictures/RileyLink%20Medtronic%20with%20smaller%20battery.png)

