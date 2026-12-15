title: Tortuga Project Journal
author: Cameron Emmert
description: A thrust vector controlled rocket using a PID loop that is fed data by sensors on a custom avionics board.
created_at: 11-28-2026 (I had a Google Doc log before, I just copied it over)

# March 2026 – Research and First Gimbal CAD

Mostly working on initial research and doing some CAD work. I spent a lot of my time watching YouTube videos, including those from BPS.space, to figure out what thrust vectoring even is. I played around with some initial CAD, but only to understand how gimbals work. This was something that took me a while to figure out - how to layer servos to control separate axes and then integrate that into a design. I think I want to create my own PCB and manufacture it instead of using a protoboard.

<img width="1667" height="527" alt="image" src="https://github.com/user-attachments/assets/2edff358-2593-49e4-8e34-a010be6fa37b" />

Total time spent: 12 hours

# April 2026 – PCB Research and First TVC Mount

Started seriously researching how to design a PCB, and I finished my first thrust vector mount. I spent the majority of my time researching and doing CAD. I started to print out a few prototypes this month.

<img width="606" height="752" alt="image" src="https://github.com/user-attachments/assets/1eb7347e-d0d7-43f5-b5bd-7bec03709b7c" />


Total time spent: 16 hours

# May 2026 – Designing and Ordering PCB v1

I designed and ordered my PCB this month. PCB Way sent me the wrong board. They were really nice about it, though, and shipped me the correct boards for free. Additionally, they let me keep the other order, which I used to practice soldering on PCBs. I haven't assembled the boards yet, but they should be coming soon.

<img width="3024" height="4032" alt="IMG_0468" src="https://github.com/user-attachments/assets/1ffa8f13-8b2d-46d1-a563-ca5a7ade12ad" />


Total time spent: 19 hours

# June 2026 – Assembling PCB v1 (and Its Problems)

Finally got my PCB this month. I was really excited to assemble and test it. I went ahead and assembled it, but there were many problems. I had pull-up resistors in series, which screwed up my sensors. I also had some blockage when trying to upload code to the Teensy with a data cable. I think I might have to redo the design, but I learned a ton this month.

<img width="3024" height="4032" alt="IMG_0652" src="https://github.com/user-attachments/assets/98111242-bc1d-4b3c-8db8-f7791db4745f" />


Total time spent: 14 hours

# July 2026 – Starting PCB v2 and Gimbal Troubleshooting

I was on vacation for most of July, so I didn't get a ton of time to work on this project. I started to design the second iteration of the PCB and did some CAD work. I am starting to understand the amount of work that is needed for this. I am having issues with my thrust vector mount. I can have each servo move individually on one axis, but not on both at the same time. I am troubleshooting, but I still don't know exactly what's going on.

<img width="3024" height="4032" alt="IMG_0675" src="https://github.com/user-attachments/assets/ea4e0233-cbe7-4ba6-a2e2-d2befa518f68" />


Total time spent: 3 hours

# August 2026 – TVC Mount Redesign and Avionics Board v2

I redesigned the Thrust Vector Mount, which will hopefully help with the issues I have been having. I ordered and assembled the new version of the avionics board. This is still using breakout boards, but in the future I might do a board with raw chips. I haven't started the software yet, but I am starting to take a look at PID and C++ concepts.

<img width="1202" height="596" alt="image" src="https://github.com/user-attachments/assets/746a1bb7-511e-41d1-81c6-c0a970163c3a" />


Total time spent: 20 hours

# September 2026 – Airframe and Battery Fix

I cut and drilled the airframe and perfected the second version of the Thrust Vector Mount. When I was troubleshooting the TVC mount, it crossed my mind that maybe I should buy a different type of battery. 450mAh 95C and 7.6v. It solved all of my issues, including my Teensy resetting.

<img width="677" height="862" alt="image" src="https://github.com/user-attachments/assets/c28aa67f-69c6-43f5-b459-690186f63ed1" />


Total time spent: 11 hours

# 10/9/2026 – Starting the Software: Sensors and PID

The official project starts, logging every time I work on it now. I just started the software a few days ago, so here is a summary of what I have done: I did some research on PID and how to implement it in C++. I toyed with the idea of adding ML to constantly tune PID values during flight, but I want to master PID loops before I play with anything like that. I started writing the PID code, but wasn't super successful. I had Claude write most of it for me so I could see what it would look like, but I am going to rewrite it. I also wrote the sensor initialization and readings. I didn't use AI to actually write any code; I just had AI review it, and it found a few bugs, which I manually fixed. Here is the prompt history:

**Barometer Section:** I was mostly just trying to understand how to structure the code and troubleshoot a few compiling errors. Everything else, including creating and managing the BME class, I did myself.

- Review this barometer code
- I am getting syntax error lines under the #includes; why?
- I am still getting issues after moving the file and installing PlatformIO
- Whyy use a boolean function for the BME class
- Should I use the same logic when programming the MPU6050

**IMU section:** Similar to the Baro section, mostly debugging and general programming questions

- Does the adafruit mpu6050 adafruit have built-in Euler Angles coming out? If so, should that be implemented into a thrust vector control system? Would that be beneficial instead of just using gyro angles? How would you implement that?
- Help debug why I can't get the correct functions from the MPU6050 library to get the data from my board
- If variables are private, can they be used by other documents that include the header
- Whyy are the identifiers undefined and giving me problems

**PID section:** I had it fix the code when I said, "apply the changes". I want to restart from scratch so I can improve my understanding of the PID controller and how it applies to my project.

- Doo I need to clamp this code
- how does this look
- Which function is a boolean?
- apply the changes and add some comments so I understand, I need to fully understand this software

(For the record, I rewrote the code myself; this was just to understand) - from me a few days later

<img width="1430" height="1040" alt="image" src="https://github.com/user-attachments/assets/cdb64fde-91f1-4c2a-ad51-c2b0793d1226" />


Total time spent: 2 hours

# 10/14/2026 – PID Fixes and State Machine

Today, I worked on manually fixing the PID and started the State Machine. I coded for around 1 hour and 15 minutes and ran into a few compiling errors, especially when using an enum for the state machine. I am making progress on the software, but I still have so much to do.

Messages:

- how do I get the acceleration from the IMU to reference it here
- launch threshold and some other variables are in setup. review the current code
- help debug why UprightDetected is incompatible with bool StateMachine::UprightDetected
- review the entire software right now

(Claude never changed my code)

<img width="1412" height="1068" alt="image" src="https://github.com/user-attachments/assets/d0ccb03d-fecf-4664-9e7d-760f1abc57d1" />


Total time spent: 1.5 hours

# 10/15/2026 – PID Class and SD Logging

I mostly worked on fixing a bunch of PID bugs, such as making sure my PID section works and finishing my getters and setters for the PID class. I also started on the SD logging portion and created a baseline main.cpp with a basic setup and loop. The SD was pretty easy because I can use SDIO on the Teensy 4.1 instead of SPI for the communication, which leads to less complexity and faster logging time. I didn't really use Claude, only for general programming questions that I could have googled and a couple of sections about syntax errors and debugging.

Messages:

- explain the compile errors for the SD section
- Help debug why PID.h can't properly communicate needed variables and functions from the PID class to the cpp file, leading to syntax errors
- I fixed many of the compilation errors and added some basic setup and empty loop to maincpp. I am still getting 9 errors though, which all seem to be related to the earlier discussed context and read-only variables
- should I move the PID coefficient to the public section of the PID class, they are read-only at the minute, which is an issue

<img width="1413" height="1033" alt="image" src="https://github.com/user-attachments/assets/1096c522-65f5-4906-8755-5ad56b295920" />


Total time spent: 1.5 hours

# 10/21/2026 – Idea: ML-Tuned PID on the Pad

I didn't work much on my project today, but an idea occurred to me that I need to write down somewhere. What if when on the pad, a machine learning library creates the "perfect" PID values. This would ensure a spot-on flight path without the risk of the AI running while the rocket is in the air. I am going to finish the simple version first and test it, then I might try this. It sounds very promising. I am going to learn more about Python and machine learning. It also gets rid of tedious tuning and Simulink.

<img width="691" height="449" alt="76220b00-8e28-11ea-84e9-8ad203a872fd" src="https://github.com/user-attachments/assets/0bd43eb9-4d3f-4b61-8334-bee1faa53f14" />


Total time spent: 0.5 hours

# 10/22/2026 – Attitude Estimator Setup

I didn't do too much today; I mostly researched how to build a good attitude estimator and created a pretty empty class with only some basic functions and updates, no math yet. I was having a little trouble getting data from the IMU class correctly into the attitude estimator part of the code without having overlapping variables and redundant declarations. I still think having an AI tuner is a good idea, but I am already having a lot of trouble with just normal PID, especially the quaternions portion I am currently working on, so I am going to hold off until I can get this to work.

Messages:

- Why is the identifier imu undefined?
- What is the best way to structure my quaternion?

(Claude didn't rewrite the code)

<img width="372" height="282" alt="image" src="https://github.com/user-attachments/assets/d458c07a-d457-4361-afe6-d78fcb4f28ed" />


Total time spent: 0.5 hours

# 10/24/2026 – The Ejection Charge Problem

Today I worked on a major engineering hurdle of this project. The ejection charge. I have to deal with it, and what seems to be the best solution is to vent it through the avionics bay so it can deploy the parachute. The biggest issue that arises with this is that the AV bay has to be perfectly sealed and at the same time removable. This means I need to add some form of a bulkhead beneath it, but I don't have the weight budget. I might just use the other variant of the F15 motor (F-15-0). This would be fine with the SRC because it is basically the same thing, just without the ejection charge.

The other alternative is to vent the F-15-4 and use a pyro on top. This would mean two bulkheads, but my AV bay would be safe.

<img width="967" height="815" alt="image" src="https://github.com/user-attachments/assets/a1ba7d70-4e40-45bd-bb51-212b8e65c93b" />


Total time spent: 1 hour

# 10/25/2026 – Software Architecture and Bulkhead Decision

I grinded a bunch on the software and it looks pretty good. My object-oriented approach makes everything easy to read, and it's super easy to add new functions. It is all tied together in main.cpp and organized by PlatformIO standards. I had a few issues working with quaternions and a Mahony filter, but I resolved them. I set up a time tracker to see how long I worked on the software, and it's currently sitting at 9 hours over the past couple of weeks. I think the solution to the hardware issue from yesterday is to have two bulkheads, one above and one below the AV bay, and then vent the ejection charge and trigger a pyro after apogee to deploy the parachute. The only issue is that my current avionics board doesn't have pyros, so I would have to redesign. I am also considering switching to raw chips instead of breakout boards if I do redesign. This would be a major step forward but also add complexity. I had AI look over the whole thing when I was done and review the structure of the software as a whole.

Messages:

- debug the software, is the object oriented approach correct. look over the entire architecture and down to small syntax errors and give me a summary on how to fix issues
- can you get rid of all the fixes that you made, I want to do the software manually and use AI as a tool to understand and write clean code by myself

<img width="1453" height="1006" alt="image" src="https://github.com/user-attachments/assets/bd813b45-7899-47e9-8f64-edbb1cf5c2e7" />


Total time spent: 2.5 hours

# 10/29/2026 – Starting the Pyro PCB

Today was all about working on my new PCB that includes pyros. I created a separate log for it because I am going to submit to Hack Club (Grounded) to get funding, but to summarize, I fixed a few overall issues with my previous design and started adding the MOSFET functionality. An issue I ran into was how to effectively separate the e-match power intake from critical components such as the microcontroller. I ended up wiring it directly from the battery so it doesn't run through the buck converter. The extra couple of volts is okay in this case.

<img width="500" height="391" alt="image" src="https://github.com/user-attachments/assets/aa855c56-fbc2-42f2-898c-2067e20c3550" />


Total time spent: 2 hours

# 11/1/2026 – Adding LoRa to the Schematic

I decided I want to also add a LoRa radio module for communication. I am using an Adafruit RFM95W breakout with 9 pins because of its availability and compatibility with the Arduino framework. This will allow me to digitally check systems before launch. An issue that I ran into was figuring out how to effectively integrate this into the software. I think I will just add another object in the software and make every write to the SD card also write to my laptop via the LoRa. I could just change the SD function to SD & LoRa functions. Then I would also have to write error messages through the LoRa and be able to access the buzzer for status checks when the board is inside the rocket. I had to make a custom schematic symbol because I couldn't find any on SnapEDA. I also spent some time wiring up the module within the schematic and adding a couple of caps.


<img width="595" height="575" alt="image" src="https://github.com/user-attachments/assets/a4039a91-c11a-48e4-9b3e-3018993f9aaa" />


Total time spent: 1 hour

# 11/4/2026 – Finishing the Schematic (Switched to BLE)

I think I finished my new schematic. For simplicity, I changed the LoRa module to a simple BLE-based HM-10. I don't really need telemetry, and with BLE I can still easily arm the rocket from 10-30 meters away. I assigned all of the footprints to each symbol. This was a bit tedious, and I had to take a minute to research how to find the correct footprints within the KiCAD library and assign them. Next time, I will work on starting the layout.

<img width="515" height="387" alt="image" src="https://github.com/user-attachments/assets/e9da82c2-ebb0-457d-8017-dd706be8dc4f" />


Total time spent: 1 hour

# 11/8/2026 – Component Layout

After finishing the schematic, I have now started the actual board layout. Today I only worked on the component layout; I didn't wire any traces yet. It took a while to fit everything into my size constraints, and I will almost certainly redo or at least alter this initial layout as I start to add traces. The overall flow feels correct in this initial iteration, though. I had to take into account factors such as cap placement and the order of the MOSFET relative to other higher-voltage components such as the servos.

<img width="1208" height="502" alt="image" src="https://github.com/user-attachments/assets/cb316e36-d836-4932-a6a9-0efb9659a61a" />


Total time spent: 2 hours

# 11/11/2026 – Routing Traces

Today was a big day where I worked on the PCB for like 3 hours. I just had to grind getting all the traces connected. I also created a ground plane in the second layer for all of my ground pins. I didn't finish, but I made a ton of progress. A big issue that is still unresolved is that the necessary 3.3V line has to run past my Teensy 4.1 module, which blocks a bunch of data pins. I might have to redo the layout; I'm not sure yet.

<img width="1196" height="480" alt="Screenshot 2026-11-11 165032" src="https://github.com/user-attachments/assets/eaffbe0d-de47-4eea-9470-0d6fb419fde5" />


Total time spent: 2.5 hours

# 11/12/2026 – Finishing Traces

I finished the traces today. I kept the 3.3V line running past the Teensy, but I shifted it down, which ultimately let me route the wires through. I organized the traces so they look much cleaner and neater. I also did the via stitching.

<img width="1221" height="487" alt="Screenshot 2026-11-14 131030" src="https://github.com/user-attachments/assets/36c017b1-6238-4b74-9311-2dc1e614ff27" />


Total time spent: 1.5 hours

# 11/14/2026 – Power Line Fixes

I fixed some issues with the power lines and had to move a couple of components to do this. The MPU6050 was cut off from power because of some data lines. Everything is looking pretty good, but I still need to make a CAD to double check clearance issues.

<img width="1257" height="487" alt="Screenshot 2026-11-23 182527" src="https://github.com/user-attachments/assets/3d5558d8-40af-4ea1-9ebf-417867a3f7c7" />


Total time spent: 1 hour

# 11/16/2026 – Indicator Fix and Servo Controller

Today was a software day. I debugged and fixed the indicator section of the code. To my embarrassment, the issue was I forgot to include the "Arduino.h" library in the header. This led to much frustration due to the amount of time I spent on the issue. I started working on the servo controller section of the software and ran into a couple of unexpected issues such as linkage ratios and servo delays. For now, I am just creating the class and creating some empty function shells for me to fill in later. I don't have time to work through all the math right now.

<img width="1371" height="1063" alt="image" src="https://github.com/user-attachments/assets/276cd711-0d3a-4619-8680-4b9094316311" />


Total time spent: 1 hour

# 11/19/2026 – Software Nearly Done and AV Bay Solved

I worked on the software a bit more today. I'm pretty much finished up. I just have to fill in the linkage ratio math. I might do the exact geometry mathematically or just measure it. I had Claude review everything and fix a few bugs. It was super helpful in spotting some issues and helping guide me through parts of this software I didn't have any experience with, especially the bluetooth. I plan to work on building my Python skills so I can integrate machine learning later. This PID loop is more of a testing phase assuming that I will have time to integrate AI and perform more original research in aerospace. I may have to save that for next year if I don't have time though.

<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/b6a4613a-9035-41f9-86dd-f102296100c0" />


Also, I think I finally solved the AV bay problem. I have the bottom blast bulkhead be removable and have a servo wire extension epoxied through.

Total time spent: 2 hours

# 11/23/2026 – 3D Model of the PCB

Today I built the CAD model of my KiCad board. I had to import some components from SnapEDA and the rest were included. I did this mainly for clearance issues regarding the board itself and my AV bay CAD work. Things are looking pretty good for the moment, so I am just doing some last minute review before I send the model away to be printed.

<img width="672" height="686" alt="image" src="https://github.com/user-attachments/assets/27c1160b-d55f-4cab-9d7b-82c61a53a3bd" />


Total time spent: 1 hour

# 11/25/2026 – Looking Into Reinforcement Learning

While reading Gymnasium documentation, I have started to grow an interest in reinforcement learning, especially its applications in robotics and rocketry. This could replace a PID controller because it can adapt to different situations such as a change in COG wind gusts mid-flight. Theoretically, if you have a good model, a fin could fall off and the rocket would correct itself. A PID controller could never do that. Still, I have to use a PID first though to confirm everything is working.

<img width="1837" height="1067" alt="image" src="https://github.com/user-attachments/assets/296e6ab3-d57b-4cf2-8854-ba6a3f328994" />


Total time spent: 0.5 hours

# 11/28/2026 - Finished PCB and worked on CAD 

I think the PCB is finished. ERC and DRC come out clear. I had to change the HM-10 to a smaller Seed Studio XIAO ESP32C3 because of space constraints. I had to add a schottky diode because this board has a usb port. I will send this board to get manufactured as soon as possible. That will allow me to start doing more testing. Additionally, I made a CAD model of a new AV bay for this board and designed a system where the AV bay stays in place with two bolts and can be easily taken out. 


<img width="1362" height="870" alt="image" src="https://github.com/user-attachments/assets/cbaed1f0-0346-4e65-a20d-b1a8df997183" />


Total time spent: 2 hours
