---
layout: project
title: Pedestrian Truss Bridge
description: Class project 
technologies:
  - Excel
featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge.webp
imagealt: Pedestrian bridge spanning a river designed using a Warren truss
---

>

As part of a class project, I had to design a pedestrian truss bridge that spans 12 meters and is able to withstand an external load of 30 kN. The bridge must have a factor of safety of 2 and a maximum deflection of 25 mm. Additionally, the bridge is supported by a pin at one end and a roller at the other end, and is built of planar, pin-jointed trusses. For my design, I selected a Warren truss design and a truss height of 2 meters in order to minimize the mass of the bridge. 

This is how I solved the problem:

I began by calculating how much force each lower joint of the bridge experiences due to the distributed load. Then, I used the method of joints to calculate the magnitude and sense of the force in each truss member. 

![Math 1]({{ '/assets/images/pg1.png' | relative_url }})

![Math 2]({{ '/assets/images/pg2.png' | relative_url }})

![Math 3]({{ '/assets/images/pg3.png' | relative_url }})

Then, I selected structural steel as the material for the bridge. I selected this material because its yield strength was suitable for the maximum tensile and compressive forces experienced by the truss members. Using the equation for factor of safety and the material properties of structural steel, I calculated the maximum possible cross sectional area of each truss member. 

Next, I used the virtual work method to calculate the minimum possible cross sectional area of each truss member by rearranging the deflection equation to solve for area. I used the maximum deflection value of 25 mm. 

![Deflection Spreadsheet]({{ '/assets/images/deflection-spreadsheet.png' | relative_url }})

![Math 4]({{ '/assets/images/pg4.png' | relative_url }})

![Math 5]({{ '/assets/images/pg5.png' | relative_url }})

![Math 6]({{ '/assets/images/pg6.png' | relative_url }})

Selecting the calculated area as the cross sectional area of the bridge, I calculated the mass of the bridge itself. 

![Bridge Mass Spreadsheet]({{ '/assets/images/bridge-mass-spreadsheet.png' | relative_url }})

Below is the final design of the bridge:

![Math 7]({{ '/assets/images/pg7.png' | relative_url }})



