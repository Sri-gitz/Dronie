---
title: "Dronie"
github: "https://github.com/Sri-gitz/Dronie"
description: "I am building a FPV drone that I can fly in first person, hence FPV. It should be High Speed and it's going to be a Spider-man themed drone.  Its parts and schematics are to be designed from scratch and assembled, flown with Beta-flight flashed onto the flight controller. I am gonna use a analog camera for ultra-low latency and 2000s look and feel for the footage."
created_at: "2026-12-05"
total_time: "0m"
---

<------------------>

Name: Dronie
Author: Srijith
Date: 12/6/2026
Update: 0.1v

#**Making the Frame**

As I do not have any CAD experience and only have extensive Blender experience, I have worked with 3d printers n the past and know how important topology is. Hence I have looked at the blueprints for premade examples and its files to figure out the dimensions and needs for the frame. 

##Mounts

+ I spent about 2.5 hours fixing the topology from STL files since the template that was made in AutoCad had terrible topology. AutoCad is not compatible with Windows 10 and unfortunately I do not have a windows 11 computer. Note to myself - I should switch to Linux =)

+ I then spent the rest of the time figuring out the correct dimensions I need for these mounts according to the parts that I am to use, So I decided on a Analog Camera system so I had to choose and fix the topology for the correct one. Note - Next time check which one you need to fix before just doing it.

+ TPU is a flexible 3d printable material, I aim to use CNC for my frame but for the mounts, TPU is recommended. For simplicity I may choose normal PLA, but again I also favor TPU. 

+ I need to use the micro TPU insert next time, this is for stability and I could switch them out for various levels of solidity.

![](https://fabricate.hackclub-assets.com/1304cb325ee4752b763a9512168aec2ee91c55d1c68cb58eebee12ef8969b15d/image-png/FixingMount.png)

![](https://fabricate.hackclub-assets.com/3854500036b2f431014881b3db410978ea7335188c282841db1b2544058ec1e5/image-png/MountsV1.png)

![](https://fabricate.hackclub-assets.com/02fa8654561b2f453cc82a3d0a0870489de1ea4b8dc6779f6f06173cc60192d5/image-png/Simple%20Reference.png)

## CNC Frame Schematics

+ The frame However must be made out of CNC and the template reference is given in DXF files. Took a while to be able to import and edit in Blender because it needs a separate plugin to be able to display which is also kind of buggy because DXF uses curves and Blender uses vertices. 

+ I am working on figuring out the dimensions of the Frame and the required hardware(bolts and nuts etc), and it is rather difficult to do in blender. 

![](https://fabricate.hackclub-assets.com/233ab502e29fc228787b7c90c249213997d7523af7c7f1e38afbafa0abe99b7a/image-png/Battery_Holder.png)

+ This is one of the pieces of the frame that I have finished. It took around 1.5 hours since I started because of plugin configuration and curves/vertices troubleshoot. This particular piece is the part below the battery, it needs to be made out of TPU because of its grip on the battery, so this is the sole exception for use of TPU instead of CNC.


### Abstract in the End

+ I was able to make the Topology better since it is very unusable when imported directly from CAD. Also figured out the AutoCad is not compatible with windows, that took like an hour which was a waste of time since it didn't tell me until I finished installing it(Not going to include in time calculation). Figured out correct material and its schematics for the Frame and Mounts.


Mounts --> TPU, Frame --> CNC

+ Had another hurdle when converting the Curves system to vertices and figuring out how to import DXF files onto Blender. Finally figured out how to fix it for one piece of the Frame, I will update on how it goes for the rest. Also figured out what video syst5em I am going to use and its correct Mount(I modelled the wrong mount the first time).

<------------------>


