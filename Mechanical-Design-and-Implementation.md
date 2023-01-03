# Priliminary design
The chess bot had two major designs, which used drastically distinctive designs for each sub-system. Chronologically, the first design never made it past sketches but served as a reference to be used for brainstorming problems. The four-week timeline for this project is short and thus during planning, brainstorming ideas, problems and solutions led to the success of many subsystems. Hardware testing and implementation are time-consuming and costly, which by the nature of this project was heavily constrained. This small-time frame led to many designs and implementations not being in order. In Figure 1 and Figure 2 we used CAD models created in Shapr3D to create digital mock-ups. The renders allowed visual analysis of compatibility between each mechanical component and allowed many errors to be solved before actual prototyping.

![image](https://user-images.githubusercontent.com/29396370/208719650-f03cda0b-8937-44f4-9234-e917160bc88b.png)<br/>
Figure 1: CAD Design of an Initial Plausible Solution <br/><br/>
![image](https://user-images.githubusercontent.com/29396370/208720010-e9078e88-2c28-4809-9434-7094aae57df2.png) <br/>
Figure 2: CAD Design of the Final Plausible Solution
 
# Final Design
The final design as seen in Figure 3 uses a thick plywood base, and the frame of the chess bot consisted of Tetrix aluminum channels secured by masking tape. Several types of tapes were widely used for their ease of removal and adjustability as making secure adjustable mounts proved difficult within the limited period. Having the plywood base allowed the project to be transported easily and reference lines were marked on the board to help secure the frame, belt supports and camera mount. A mix of Tetrix screws and rivets was used to connect the metal channels. Again, masking tape was used whenever typical fasteners could not be used due to dimension differences. The servo electronics were center mounted to allow the latch cartridge to move freely while cable extenders were used to connect the X-axis motor and limit switch. A set of black and white FDM-printed chess pieces was used alongside a light and dark purple board to enable OpenCV detection. Near the end of testing, an umbrella shade was placed over the bot to remove light artifacts that would result in faulty piece detection.  

![image](https://user-images.githubusercontent.com/29396370/208720424-834fb1b3-d35a-46ec-a749-f44374ea2c94.png)<br/>
Figure 3: Final Iteration of the Robot, with Wooden Camera Frame and Umbrella Shade <br/><br/>

# Gantry System
The goal of the bot’s gantry system is to move as fast and accurately to indicated positions by the software. This resulted in design ideas that were refined to focus on speed and accuracy.  
## Overhead Rack and Pinion Gear
The robot uses a rack and pinion gear, which allows smooth movement on a single axis and when two rails are used, it gives the piece latching mechanism free movement across a plane; in this case a chess board. However, considering mechanical requirements of speed and accuracy, a rack and pinion would have too much friction and inertia due to the motors being connected directly to the pinion gears. This decrease accuracy and speed and thus a modification of the design was made to use timing belts and pulleys to move the pinion gear along the rack.  

![image](https://user-images.githubusercontent.com/29396370/210297516-c243bc21-4d2a-4f63-bbfb-b23fbe5f2238.png)<br/>
Figure 4: Early Concept Sketches of Rack and Pinion Gear Rails. <br/><br/>

Since power was moved away from the gear to an external set of belts and pulleys as seen in Figure 4, the pinion acted as a freewheel which meant the teeth produced meaningless friction that would slow down the system and be a source of errors. As a result, this early design was dropped in favour of designs with lower friction.

## Smooth Cylindrical Rods with Linear Bearings
A smooth cylindrical rod and linear bearings is the industry standard for linear movements. During the design stages, the system was considered due to its low friction and high tolerances. Two sets of rails (four in total) would construct the necessary frame for x and y axis motion. Designing components around the linear bearing itself is also simple, due to its simple cylindrical shape that allows press fits and zip ties to be used. An example can be seen in Figure 5.

![image](https://user-images.githubusercontent.com/29396370/210297591-56983718-d454-4dec-aec5-f4e9ac8fb37e.png)<br/>
Figure 5: 8mm Linear Bearing with Smooth Rods <br/><br/>

_Note: A set of linear rails and bearings were acquired from the WATiMAKE lab shown in Figure 5 but the design choices were already finalized and thus the parts were taken as backup._

A system with linear bearings seemed promising but there was a major flaw, the price of the components. Sourcing smooth round rods and linear bearings would be costly and out of scope for this project and alternative designs that use cheaper or more accessible components were considered.  

## Square Rods with Ball Bearing Slides
Metals rods with a combination of a bearing still seemed like the best solution for a linear axis. Since precision tool rods were costly, metal squares in conjunction with 608 ball bearings was considered. The weight of the mechanical systems would keep the ball bearing slides in place, and in the Chess Bot's application, it would provide enough smoothness to operate. The 608 bearings were common as they are primarily used in skateboards and spare bearings were used. Metal squares are common in hardware stores and the Engineering Machine Shop (EMS) at a low cost. A prototype can be seen in Figure 6. 

![image](https://user-images.githubusercontent.com/29396370/210297706-f28c9b7e-a366-4945-b066-177144096617.png)<br/>
Figure 6: Initial Prototype of Frame with Prototype Linear Slides <br/><br/>

![image](https://user-images.githubusercontent.com/29396370/210297727-f027da7f-39b3-4a20-8fce-17aaf4addf4c.png)<br/>
Figure 7: Prototype of Linear Slides <br/><br/>

![image](https://user-images.githubusercontent.com/29396370/210297751-870f98cc-3546-4ab4-a978-d2ee830de040.png)<br/>
Figure 8: Final Iteration of Linear Slides <br/><br/>

Further refinement of this design from Figure 7 to Figure 8 resulted in tighter tolerances to reduce the horizontal rail(x-axis) non-orthogonal shift which would put stress on the belt, gears, and motor as it greatly increases friction. Throughout the building process, the lack of the right length of 5/16” square rods meant using the backup steel tools rods instead since the length was constrained by the 12x12” chess board. It ended being benefiting the design as by coincidence the tool rods had common dimensions to structural hardware from the Tetrix system

## Timing Belt System Used Alongside Rails
A belt and pulley are a great way to transfer power from the motors and move the x-axis carriage and piece latching mechanism. Originally to be comprised of Lego parts, it was later replaced by a purchased kit of GT2 timing belts and pulleys. With previous experience in assembling 3d printers, a similar system was implemented with an EV3 motor, and an idler holder made from Lego shown in Figure 9 and 10.

![image](https://user-images.githubusercontent.com/29396370/210297983-b14b0fa3-35f3-4f13-b2ce-e3256d0da124.png)<br/>
Figure 9: Idler Support for the Y-axis Belt<br/><br/>

![image](https://user-images.githubusercontent.com/29396370/210298005-a455c8e9-83d2-4d47-a766-3fbf5660cf57.png)<br/>
Figure 10: EV3 Motor Support in Y-axis<br/><br/>

![image](https://user-images.githubusercontent.com/29396370/210298051-67161b88-9ba7-4f50-a00a-6736e9b0ab3e.png)<br/>
Figure 11: Idler Support the X-axis Belt <br/><br/>

![image](https://user-images.githubusercontent.com/29396370/210298078-12503863-3299-4100-bb9e-5619b161144e.png)<br/>
Figure 12: Belt Clamp

In Figure 11 and 12, the belts are cut to length and joined by a 3D-printed clamp with grooves to grip the teeth. For the X-axis the belt system is rotated 90 degrees to allow it to connect to the piece-latching carriage. The ends of the belts were pulled for tension and secured down by double-sided mounting tape.

Movement of the Y-axis was done by connecting the X-axis rail to the belt via mounting tape. An additional acrylic crossbar was added under the metal square. It is important for the Y-axis belt to be in the center as it keeps the X-axis rail perpendicular to the side rails.

## Limit Switches
Real-world CNC machines use many forms of limit switches as calibration tools to set the maximum move range. As the chess bot's gantry system needs high precision and accuracy while moving at high speed, it is expected that the motors to go out of position. Touch sensors enable maximum and minimum limits that prevent the gantry from moving beyond a functional position to reduce damage when errors occur while recalibrating when it does go out of position. The initial plan was to have 4 touch sensors in both directions of the X and Y axis but after testing with a multimixer, the debugging was predicted to consume too much time and was abandoned. A corner setup was created with two limit switches to enable calibration as the encoder would limit the minimum movements instead. Figure 13 shows the X-axis limiter that was used in the final system. It proved effective as the movement became more accurate and the recalibration system keeps solving this issue. 

![image](https://user-images.githubusercontent.com/29396370/210298236-cf27b8a6-818f-4ed0-a971-91836b1c7047.png)<br/>
Figure 13: X-axis Limit Switch <br/><br/>

# Piece Locking Mechanism
For the robot to move chess pieces, a mechanism had to be created to latch or grab onto each piece. The design had to be reliable with a minimal failure rate as it is important to the core functionality of playing chess autonomously. Many designs were considered and scrapped during the concept phase as testing was delayed because the chess board and pieces were obtained much later. 

## Claw-Based Overhead
Early concepts utilized a claw, from the Tetrix kit or constructed using Lego pieces to grab the neck of the chess piece and lift it above the entire board to make moves. This was combined with the overhead system shown in initial sketches as it allowed ease of odd movements like the knight. 

## Magnetic Overhead
A refinement of the overhead claw was to use a magnet and custom chess pieces that they it latches onto the piece and lifts it slightly off the surface. This however caused in issue where knight movements were obstructed as the magnetic latch would not lift the piece high enough over the entire set. A Z-axis movement could be constructed to solve this issue but by utilizing small pieces in a large square to allow the pieces to fit in between each other on the line. This prompted the design of custom chess pieces. An example of the overhand head design can be seen in this Figure 14 below.

![image](https://user-images.githubusercontent.com/29396370/210298313-f0a60334-c18f-4d11-950d-09f7a340fff3.png)<br/>
Figure 14: Early Overhead Magnetic Latch Sketch <br/><br/>

## Lever actuator
A refinement of the overhead claw was to use a magnet and custom chess pieces that latch onto the piece and lifts it slightly off the surface. This however caused an issue where knight movements were obstructed as the magnetic latch would not lift the piece high enough over the entire set. A Z-axis movement could be constructed to solve this issue by utilizing small pieces in a large square to allow the pieces to fit in between each other on the line. This prompted the design of custom chess pieces.  

The two builds of the chess bot had two different levers because of the implementation of piece ejection. Initially, the lever was a crude quick arm connected to the servo that enabled piece movement to be tested. On the rebuild, the lever arm needed to have the servo offset accounted for to allow the latch to fully traverse the board. It also needed to be rigid and not break when pulling a chess piece off the board. This led to a bigger, more robust arm that is longer to reduce the arc of movement when unlatching. A round 6x3mm neodymium magnet was placed in the grooves of a Lego piece part of the lever arm and secured by tape. Fine-tuning of the servo angle allowed the latch strength to be adjusted and friction between the piece and arm. Many initial sketches were created for this design shown in Figure 15.

![image](https://user-images.githubusercontent.com/29396370/210301548-8a518258-6f25-45e9-a3e0-2b7f43f19d2f.png)<br/>
Figure 15: Sketch of Lever and Piston Method to Actuate the Magnet <br/><br/>

## Electromagnet
An electromagnet performs the same job as a lever actuator, but it is controlled by an electrical signal instead and does not shift the piece at all because the magnetic field is turned off or on at once. The issue with utilizing this technology in a design is the incompatibility with the Lego EV3 system. A solution was to use a servo to control a manual electrical bridge connected like the design in Figure 16 to the electromagnet but it was over-engineered while adding additional costs to a tight budget.

![image](https://user-images.githubusercontent.com/29396370/210301684-66c883de-fa08-43c9-ab4c-690e98c492d8.png)<br/>
Figure 16: Sketch of Electromagnet Connected to a Servo Relay <br/><br/>

# Chess Set
The chess set was initially considered a minor factor in the chess bot's functionality and a regular chess set was to be used. Considering the overhead grabber design, the chess pieces would be grabbed by the ring near the neck of each piece. This would be possible if all the pieces had similar heights but were impossible to find from a purchasable set. Custom pieces had to be created and each variation was a result of the change in the latching mechanism.






