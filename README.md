---
title: "Dronie"
github: "https://github.com/Sri-gitz/Dronie"
description: "I am building a FPV drone that I can fly in first person, hence FPV. It should be High Speed and it's going to be a Spider-man themed drone.  Its parts and schematics are to be designed from scratch and assembled, flown with Beta-flight flashed onto the flight controller. I am gonna use a analog camera for ultra-low latency and 2000s look and feel for the footage."
created_at: "2026-12-05"
total_time: "13h"
---

# December 6, 2026: Designing the Mounts & Frame for the Drone

Name: Dronie
Author: Srijith
Date: 12/6/2026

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

**Total time spent: 4h**

# December 13, 2026: Finished the Frame and hardware list - (Bolts and Nuts)

#Name: Dronie 
#Author: Srijith 
#Date: 12/13/2026 
#Update: 0.2v
##AI USAGE DISCLAIMER## 

/
AI was not used to generate any of the mesh, render or creation of any assets. AI was used for research purposes only.
/

I am currently deciding on the parts for elctronics, but here is the hardware list that I currently need for sure.
/
*M3 × 16 mm
*M3 × 5 mm - Heat set
*M3 22mm standoff (Probably Aluminum)
/
**Frame** -

Finished the modelling of the frame, and it took a long time to get it onto blender and figure out the dimensions and such because of the .STEP, .STL and .DXF files that were hard to convert into .STL and .GLB files to render. I will go over these in more detail below. Here's a 4k render of the parts needed to be CNC'ed and TPU printed.


/
![](https://fabricate.hackclub-assets.com/d655393885ee501a726f6fa2ba0fde65ccd8a09ce9d1157fe73a823dc4aa14e6/image-png/Render.png)
/
The template file I used had their files in .STEP and .DXL, whcih needed to be converted into either .STL or .GLB. This couldn't directly be imported into blender, so I had to look for blender plugins and online converters to get the job done. .DXF files were able to be converted into curves in blender, which had to be converted again into mesh to be modeled. .STEP files however needed to be converted using Online Converters, which had somewhat difficulty to find a reliable source. Next the files needed to be resized, and re arranged because they don't have a size requirement as .STEP and .DXF files. Initially they were set to meters - 33 meters for example, which had to be sized down to 33 milimeters.
/
The Red-Orangish parts are the ones that are to be made out of TPU, I have left several antenna options because I am still working on the electronics of this drone.(Note: Make them Redder to match the spiderman theme.) To actually mount them, I need some M3 Brass Heat-Set Inserts, which I would need to push in myself using a soldier. the decision to have a camera mount to be made out of TPU took me some research as TPU cannot had threading within. Whereas the given example with a CNC based Mount would've had threading built-in and more sturdy, but costs more. I can to the conclusion to use the brass inserts instead because they are a lot cheaper and can have multiple prints, while also being shock absorbent.
/
The normal black parts are to be made out of Carbon Fiber(CNC). On the frame, I would need to mount standoffs with sunk nuts(KFS2 M3 self-clinching press nut). M3 16mm screws to both plates together.
for the arms, I modeled protruding arms, with 2 guards instead of 1. The difference can be seen in the picture given - compare it to my render.
/
![](https://fabricate.hackclub-assets.com/88952e0d03fe8beabc48b21155baccfde73aaa3191702ecc79b26cc25f8cbf1e/image-png/ThumbVar2.png)
/
Putting it all together for the final render also took a little more than an hour, because I had to figure out how to append and find quality textures. Assigning these textures and there roughness maps took some time, along with the lighting and rendering(The image is 4k, and the textures are 2k - spread across a couple of objects, blender had to split the image into 4 and then render each one separately before stitching them back together - because I only have 4gb vram on my workstation GPU).

**Total time spent: 4h**

# December 21, 2026: The Finalized Hardware - Electrical - Printing List and Note

# Hardware and Electronics and Printing
Can I start off with OMG! Drone parts are so expensive nowadays, I had to scour Ali-express to get the budget under 500 dollars. US stores barely have inventory, and if they do its very inflated. Okay, lets start with the electronics just as I did.

## Electronics
To make a drone we need some important parts. Well it should fly so we definitely need some motors and propellers. These need to be concurrent with the battery, I chose 6s for the voltage stability and chose 1950kv(how fast the motor spins) for snappy movement. I name of my motors is AxisFlying V2 1960 KV.

*   **The link to the listing:** https://www.aliexpress.us/item/3256809125177387.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+25.29%21USD+25.29%21%21USD+25.29%21%21%21%402103138417979090936935558e0dd8%2112000048706142019%21ct%21US%218597256855%21%212%210%21&gatewayAdapt=glo2usa
*   **Along with the battery:** https://www.aliexpress.us/item/3256813310736215.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+82.80%21USD+25.38%21%21USD+25.38%21%21%21%402103138417979090936935558e0dd8%2112000061304838005%21ct%21US%218597256855%21%211%210%21&gatewayAdapt=glo2usa

Next, we need something to actually control the drone, that is where the FC(Flight Controller) comes in. It calculates the thrust and angle of the drone to make it fly in the exact angle that you control with your remote. It then passes its instructions to the ECS(Electronic Speed Controller) which is what actually routes the electricity from the battery using volts(basically instensity) to the motors and controls the thrust. These two boards make up the stack. I am using the DAKEFPV 4 in 1 F405 V4 BLS 70A STACK 30x30. F405 is the FC and 70A is the electricity rating for the ESC.

*   **Link to the stack:** https://www.aliexpress.us/item/3256812410491849.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+49.55%21USD+45.09%21%21USD+45.09%21%21%21%402103138417979090936935558e0dd8%2112000058806730117%21ct%21US%218597256855%21%211%210%21&gatewayAdapt=glo2usa

![](https://fabricate.hackclub-assets.com/9650a4e9251623d7eae383aecb4933c9447c46b0eeca1a7bcb0cde085bb3542f/image-png/image.png)


Well we have a way to control the drone, but how do you get your instruction to it? That is where the ExpressLRS(ELRS) comes in. It is basically the reciever from your controller. I chose the - RadioMaster RP1 V2 ExpressLRS 2.4ghz Nano Receiver. And you have to send your instructions from your controller, and its built in. I chose the - Radiomaster Pocket Crush Radio Controller ERLS - Blue

*   **Link to the reciever:** https://www.buddyrc.com/products/copy-of-radiomaster-rp3-expresslrs-2-4ghz-nano-receiver?variant=44175974236398
*   **Link to the Controller:** https://www.buddyrc.com/products/radiomaster-pocket-crush-radio-controller-erls?variant=45709500678382

Well now we can control our drone, but how do we see where to control it. Its the FPV(First Person View) part of a FPV drone. That is where our Camera, Goggles and VTX come in. In newer drones, they use HD camera made by DJI, but those are very expensive. The older ones are analog, and they are very old school vibes. Just think of a CRT tv. That is what those look like. we need Goggles, to actually see the video, and the VTX transmits the video to our goggles. I chose the Caddx Ratel 2 camera, a HISINGY FIREFLY SMART & FIREFLY FPV-FPV GOGGLES and a JHEMCU VTX20-600 5.8G.

*   **Camera:** https://www.aliexpress.us/item/3256813325831427.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+33.99%21USD+33.99%21%21USD+33.31%21%21%21%402103138417979090936935558e0dd8%2112000061297393521%21ct%21US%218597256855%21%211%210%21&gatewayAdapt=glo2usa
*   **VTX:** https://www.aliexpress.us/item/3256808920701047.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+29.49%21USD+29.49%21%21USD+29.49%21%21%21%402103138417979090936935558e0dd8%2112000060290920070%21ct%21US%218597256855%21%211%210%21&gatewayAdapt=glo2usa
*   **Goggles:** https://www.buddyrc.com/products/hisingy-firefly-smart-firefly-fpv-mini-drone-copy?variant=46007043424494
*   **Antenna:** https://www.aliexpress.us/item/3256801225129234.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+4.44%21USD+4.44%21%21USD+4.44%21%21%21%402103138417979090936935558e0dd8%2112000015984450018%21ct%21US%218597256855%21%211%210%21&gatewayAdapt=glo2usa

Ok, so we can fly our drone, but if the batteries run out, we cannot get more everytime. So we need to buy a charger. I chose the SkyRC B6 neo charger.

*   **Charger:** https://www.buddyrc.com/products/skyrc-b6-neo-200w-dc-charger?variant=44597002076398.

And how can we forget, we need propellers to spina and lift our drone to actually fly. These are recommended to be 3 bladed and 5 inches of diameter(I chose 5 inches for my drone). Any brand really, I bought some off of Ali-express - https://www.aliexpress.us/item/3256809787513850.html?spm=a2g0o.cart.0.0.6a0138datxtBuB&mp=1&pdp_npi=6%40dis%21USD%21USD+3.66%21USD+3.66%21%21USD+3.62%21%21%21%402103138417979090936935558e0dd8%2112000050759766706%21ct%21US%218597256855%21%212%210%21&gatewayAdapt=glo2usa


-----------------

Now for the hardware, we need screws, bolts and standoffs. The ones provided in the example step file are the following. (Written by me, formatted by AI)

**M3 Bolts, Standoffs & Locknuts (AliExpress)**
* **M3 × 22 mm Wafer-Head Allen Bolts:** `1x` 50-pack (`$3.59`) — used for arm & stack mounting
* **M3 × 16 mm Button-Head Allen Bolts:** `1x` 50-pack (`$3.69`) — used for mounting  plates to standoffs and camera side brackets
* **M3 × 22 mm Knurled Aluminum Standoffs (Black):** `1x` 10-pack (`$3.49`) — used for the main body frame height (middle-to-top deck)
* **M3 × 30 mm Knurled Aluminum Standoffs (Black):** `1x` 10-pack (`$4.29`) — used for the front camera cage and tall body columns
* **M3 Nyloc Locknuts (Black Carbon Steel):** `1x` 25-pack (`$1.67`) — secures arm with bolts and stack screws against vibration

**Printing Files and Materials**

And last but not least the actual frame where all the items go into and mounted onto. The frame is basically all the Step files and STL files that I had to wrestle in the beginning to get into blender. Turns out I didn't have to do all that anyway, because I found a converter website that converts everything into .step for me. The CAD files will be uploaded onto the repository. This was necessary for the printing service. 

The material that need to be used are PETG(mostly because I scrapped the TPU) and PETG-CF(Carbon fiber enforecd). The arms will be the only part that is PETG-CF and everything else form the plates to the Camera Mounts will be normal PETG.

*Final Note* - This took so much time tracking down the parts for it to stay under budget. The parts are not in stock in many US retailer leading me to look for them on Ali-express. My main thing is that the initial few hours on blender were useless because they could've been converted directly, and that next time I should invest into learning CAD instead of trying to emulating it into Blender.

**Total time spent: 5h**
