
# Spinning Cd #

<img width="487" height="449" alt="Screenshot 2026-11-08 3 44 23 PM" src="https://github.com/user-attachments/assets/1e4d8652-7f5f-491b-abc8-ec6f049a3803" />







The Spinning CD is a 3D printed case that has a disc that spins with a motor connected by switches, potentiometer, 
and a USB-c module. 


**Overview**

The Spining Cd is 3D printed case that has 4 separate parts that connect to each other.The first part is the cover of the Spinning Cd making so the CD doesn't spin out. The second is the disc that is connected to the DC motor through a 3D printed holder so the motor doesn't move while powered. The 3rd is another 3D printed case that holds the disc so it can spin freely. Finally the last 3D piece is as a base for all the electronics to stay and letting the Spining Cd sit in place on any surface. 

The Spinning CD main function is to spin a 3D printed disc so it could spin your favorite CDs in your own collection! 
I wanted to make this because I saw that most art wasn't very personal to people who change their uniqueness's and personality during life, this projected can change based on people personalities from there favorite CD's. You can use music CD's, Game CD's Blue-ray CD's, DVD CD's and more!

**Features**

- USB-C Module Port Female 
- Adjustable control from potentiometer
- Switch controlling on and off. 
- Dc Motor spinning 3D Disc
- NMOS Mosfet Voltage Regulator for better speed controll with potentiometer
- Custom Onshape 3d Model 

**Safety**

- The DC motor spins fast to injure your hands. Keep your hand off the Dc motor when spinning 
- Do not touch the inner case you will get hurt due to the high speed of the CD  
- Do not touch the bare wire with hands when powered
- Do not increase potentiometer for too long will cause over heating in motor and USB-C module.
- Mosfet Voltage Regulator will get slightly hot so do not touch it (even though it is designed for power)


### Bill of Materials ###
| Component | Quantity | Price | Link |Description|
|---|---|---|---|---|
|Spark Fun USB-C Breakout - Horizontal Female | 1 | 4.25$| [Buy](https://www.sparkfun.com/sparkfun-usb-c-breakout.html) |USB TYPE C FEMALE
| Rocker Switch - SPST (round)| 1 | $0.75$ |https://www.sparkfun.com/rocker-switch-spst-round.html|SWITCH|
|NMOS Mosfet Voltage Regulator| 1 |$0.99$|https://www.jameco.com/z/LM350T-KEC-Corporation-IC-LM350T-1-2V-to-33V-3A-Adjustable-Positive-Voltage-Regulator_23940.html |Mosfet|
|Potentiometer| 1 | $1.25$ |https://www.sparkfun.com/rotary-potentiometer-10k-ohm-linear.html|Speed Control Potentiometer|
|DC Motor| 1 | $2.64$ |[https://kuriosity.sg/products/motor-dc-r300c-with-wire?variant=54511336718649&country=US&currency=SGD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic](https://www.amazon.com/Reland-Sun-R300C-Hobby-Perfect/dp/B09138TYL6/ref=sr_1_2?dib=eyJ2IjoiMSJ9.TK5hi0Vkj7Xkla1uLQRy6juLQNGfc8SoDSKRfaXnqZZjioPwfJf0HaCgIPTXxGzJkb3VlD-HhZIGG5im37hl3sc1ddN-LNjCm9qYTv2ULRIoTNgxCPiO9UvmFe9gaC6KMjRQBJDvjceMDV6cca5M0UuAFReAmh6dG-IShlgTPF8v2c_rVxzBe1Nzc2GeXX2EkFYDqIdNVYTNRI9L4MAsxYtAdkLFUL5yZPubMe3UrvqXPlR2vH0Mg3C5VcrsVnpSLwMbB6K-A90UgyTckwEYkoDDtLTSYnKYtTokN7Yv3F0.xUWDciR4nKbak9fs-v9f5XoG-tOf4FWRTKSAodVhRcM&dib_tag=se&keywords=r300c+motor&qid=1795183059&sr=8-2) |Motor|

|**Total: $9.88** | |
(I have the potentiometer and Mosfet, but need the motor, switch, and USB-C female Port for the project)

### Wiring
USB type C Female Port --> Rocket Switch --> potentiometer --> NMOS transistor mosfet --> DC Motor --> GND

<img width="833" height="454" alt="Screenshot 2026-11-10 8 09 03 AM" src="https://github.com/user-attachments/assets/f65fa5d5-b6b1-4114-97ab-cfc017f746a1" />

<img width="401" height="334" alt="Screenshot 2026-11-10 10 13 16 AM" src="https://github.com/user-attachments/assets/f1d6f3f8-f01c-4172-bf99-5f601270d882" />


(Switch not included due to no switch control on Tinker-CAD) (Would start from USB type-C female port (Power source) to switch then exit out to potentiometer) 


### Assembly ###


1. First nudge the dc motor onto the 3D printed hole while snapping the top cover 3D print and the 3rd layer of the 3D print together, though the second print (disc) in-between them making the motor in place.
   (like so)

<img width="904" height="742" alt="Screenshot 2026-11-30 8 07 36 PM" src="https://github.com/user-attachments/assets/4365f8c2-6a53-4607-b89b-d58c5ede76ce" />

2. Next hot glue the USB-c female port to the electronic base hole called "Charger" (be careful not to hot glue the actual USB-C pins but instead hot glue the bottom of the USB-c onto the electronic base so it won't heat up the USB module. (there is no 3D printed hold for the USB-C Port so nudge it inside carefully while hot gluing it onto the bottom.  

<img width="667" height="649" alt="Screenshot 2026-11-30 7 53 50 PM" src="https://github.com/user-attachments/assets/3176ddaf-e5a5-4542-b52c-634b9059d26e" />

3. Next hot glue and connect the potentiometer onto the electronic base hole where it says "SPEED" like so (hot glue the potentiometer base not the pins or the actual knob or else it will not move)

<img width="608" height="690" alt="Screenshot 2026-11-30 8 36 43 PM" src="https://github.com/user-attachments/assets/f4a1dd55-8383-4865-a183-9fe2e1244da7" />

4. Carefully and lightly hot glue the Mosfet onto the eletronic base, it might get hot too so be careful not to hot glue to too much (make sure you already solder your wires or it might get complicated!)

<img width="567" height="549" alt="Screenshot 2026-11-30 8 17 08 PM" src="https://github.com/user-attachments/assets/c0b76a84-145d-4705-8b10-40387cd207bc" />

5. Lightly shove the rocket switch onto the designated hole and hot glue around it making sure none of the hot glue touches the metal contacts. 

<img width="785" height="838" alt="Screenshot 2026-11-30 8 30 40 PM" src="https://github.com/user-attachments/assets/1b80c0f3-11b4-4f05-9bf4-d58bc797ccef" />

6. Finally connect everything by first snapping the top cover with the third 3D print with he disc in-between (if not done in the first step), then layer the 3rd piece to the electronic base. (if you didn't solder the contacts and pins to everything do it now) The DC motor should be in place in the middle with a 3D printed holder for it so it doesn't spin off (there are designated holes so the GND and Power wire can go through. (Enjoy!)

<img width="817" height="628" alt="Screenshot 2026-11-30 8 32 50 PM" src="https://github.com/user-attachments/assets/c852d2a0-0007-4864-a1b1-44f0c9890e0e" />



### MORE ###
- There is no firmware or code for this specific project 

- Only pictures show rendering of 3D model, schematic, and TinkerCad circuit

- No real life build (for now!)
  
- Sorry for long links for BOM

-https://cad.onshape.com/documents/432706d2719ace1704106f23/w/be40ce240dd23c4e41edff96/e/134650a2a4d9e0a3f461eebe?renderMode=0&uiState=6b1ddafdc025c3e7ad94c516 Link for Onshape
  
### (MORE IMAGES) ###


<img width="450" height="467" alt="Screenshot 2026-11-18 1 22 22 PM" src="https://github.com/user-attachments/assets/4f7f61fb-c071-4d41-8477-36e1f9cec6b4" />




<img width="729" height="454" alt="Screenshot 2026-11-19 12 26 42 PM" src="https://github.com/user-attachments/assets/d0d418b3-cfe7-4d31-88dc-90e85e27b282" />




