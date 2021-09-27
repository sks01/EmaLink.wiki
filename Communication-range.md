# Theory
EmaLink is a device that enables communication from a phone to an insulin pump. The communication from the phone to EmaLink is done via Bluetooth, over the 2.4Ghz band. The communication from EmaLink to the pump is done on 433Mhz (for Omnipod), on 868Mhz (for Medtronic WW pumps), or on 916Mhz (for Medtronic NA or CA pumps). As such, there are several factors that limit the communication range:
* the distance between the phone and EmaLink; According to the Bluetooth specification for class 2 devices (most phones), communication works reliably up to 33ft or ~10m. Depending on the specific conditions, the real range may be 1-15 meters.
* the distance between the EmaLink and insulin pump; limited by the transmit power, receiver sensitivity, antenna gain of the EmaLink and the transmit power, receiver sensitivity, antenna gain of the Medtronic/Omnipod
* obstacles in between the phone and EmaLink or the insulin pump and EmaLink; any obstacles will reduce the range but the most impact will have metallic object or object with high content of water (including the human body)
* metallic objects that are close to EmaLink, close to the phone or to the insulin pump; the close metallic objects will change the resonant frequency of the antenna and make it less efficient, reducing the communication range

The maximum range can be measured, the minimum range is always close to zero. If you don't believe that, try placing the insulin pump in a closed microwave oven (a device that shields very well radio frequency) and try to connect Riley/Orange/Loop/EmaLink to it.

# Maximum range testing procedure
Chose a testing area where you have can have a direct line of sight in between EmaLink and the insulin pump of at least 100ft/30meters.  
Fully charge the EmaLink.  
Place the EmaLink on non-metallic support (wooden table, piece of furniture, …), at least 2ft away from big metallic objects or body of water (including the human body).  
The insulin pump wearer should stay at 5->100ft away (increasing as the test progresses) from EmaLink, with the pod directly visible from the place where EmaLink is placed.  
The tester should have the phone and sit 3-10ft away from the phone (not too close, this will influence the range to Omnipod).  
To have replicable results, please test with the insulin pumps in normal use as the human body will change the maximum range.

## Establishing best EmaLink and Omnipod relative orientation:
1. Put EmaLink Standard on one of the 6 sides and take a picture of it
2. Have the Omnipod user sit in a comfortable position, with the insulin pump facing the EmaLink, 5ft away
3. Run “Get Pod Status” in Loop and take a screenshot of the result; repeat this step 3 times
4. Keep EmaLink on the same side but rotate it 180 degrees vs. Omnipod (so with the opposite side facing Omnipod); take a picture on EmaLink; do step 3
5. Place EmaLink on one of the other 5 sides; do step 3
6. Do steps 4-5 for each side and each orientation; at the end, you should have tested EmaLink in 12 different positions, getting Pod Status 3 times for each
7. Have the Omnipod user sit in a position that makes another side of Omnipod face EmaLink. You have 5 potential sides to test. Repeat steps 3-6 for each of the Omnipod sides.
8. Look at the test results and see which is better; A better signal strength is a combination of smaller “receiverLowGain” (0,1 or 2) and higher radioRSSI (23-60).

Once you identified the best way to position EmaLink vs. Omnipod, you can start increasing the distance between EmaLink and Omnipod until you no longer get a response on the Get Pod Status command. The last distance where you got a result on “Get Pod Status” will be considered as the maximum range for that device, in that relative position vs. Omnipod.  
Don’t forget to take pictures and screenshots at each step. Also, note the distance between Link and Omnipod.  
In the end, you should have a document with test results at each distance you tested.

# Test results
Following the procedure above, different users have tested the range and shared them with me.  
**Disclaimer: as the procedure is conducted by different users, in different conditions with different *Links, the results can vary widely** 
![Robert range tests Omnipod](https://github.com/sks01/EmaLink/blob/master/pictures/Robert_range_tests.png)

## EmaLink Maxx Omnipod
* Robert: 55ft/17m

## EmaLink Standard Omnipod
* Robert: 60ft/18.5m

## EmaLink Micro Omnipod
* Robert: 55ft/17m

## EmaLink Nano Omnipod
* Robert: 25ft/7.5m

## EmaLink Pico Omnipod
* Robert: 20ft/6m

## OrangeLink Pro Omnipod
* Robert: 45ft/13.5m

## RileyLink W2 Omnipod
* Robert: 20ft/6m

## Looplink Omnipod
* Robert: 25ft/7.5m