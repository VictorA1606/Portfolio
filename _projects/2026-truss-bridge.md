---
layout: project
title: Truss Bridge
description: Constructing a Working Bridge
technologies:
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/large-steel-bridges.png
---

> 📄 **Introduction**

For my ENGRD 2020 Class (Statics and Mechanics of Solids), I was tasked with designing and optimizing a lightweight pedestrian truss bridge intended to span a narrow gorge in Ithaca, New York. My objective was to develop a structurally safe, stable, and material-efficient bridge while minimizing its overall weight.
The bridge carries a 30 kN pedestrian load shared by two identical trusses (15 kN each) and had to meet a minimum factor of safety of 2.0 and a maximum vertical deflection of 25 mm.
Throughout this project, I applied principles of engineering statics, structural mechanics, and material selection to determine a suitable truss configuration, analyze internal member forces, and optimize cross-sectional dimensions. I chose a Pratt truss with 14 joints and 25 members, calculated member forces using the method of joints and sections, and selected 6061-T6 aluminum tubes sized for stress and buckling. I then compared design iterations to reduce weight and checked the final design, including self-weight.
The final bridge has a mass of 68.65 kg, a lowest factor of safety of 2.03, and a deflection of 13.95 mm, within the 25 mm limit.


> 📄 **Initial Sketches**

<img width="2236" height="975" alt="Design 1 Pratt Truss - Initial Design" src="https://github.com/user-attachments/assets/4ab60c93-028a-476a-830b-805242bba159" />
> I chose the Pratt truss because of its ability to distribute vertical loads efficiently. Its longer diagonal members are primarily in tension, while its shorter vertical members are primarily in compression. This helps reduce the risk of buckling and allows for smaller member dimensions where possible. A Warren Truss Design wasn't considered for this project.

> 📄 **Dimensioned Drawing**

<img width="759" height="401" alt="Screenshot_5-12-2026_4125_" src="https://github.com/user-attachments/assets/0b3410c3-bc9f-4d54-b1a9-2d69be0e29b9" />

The final design is a planar Pratt truss with a 12 m span, divided into six 2 m panels. The truss is 2.4 m tall, within the 2.0 to 3.0 m height limit. It has 14 joints and 25 members: the bottom chord (A to G), the top chord (H to N), vertical members, and inclined diagonals. The diagonals are 3,124 mm long and sit at about 50.2° from the horizontal. The bridge uses two identical trusses spaced 2.0 m apart, and each truss is supported by a pin at one end and a roller at the other.
All members are 6061-T6 aluminum tubes, and I used three sizes to match each member's load:

-60 mm × 2 mm: the six most heavily loaded members (the four central top-chord members IJ, JK, KL, LM, and the end members AH and GN).
-50 mm × 1.5 mm: the four members with moderate loads (HI, MN, BI, FM).
-35 mm × 1.5 mm: the remaining 15 lightly loaded members.

Using three tube sizes instead of one lets me put material where the forces are highest and cut weight elsewhere. All dimensions on the drawing are in meters, and the drawing is not to scale.

> 📄 **Free-Body Diagrams**

<img width="1161.5" height="370" alt="Design 1 Pratt Truss - Loads and Reactions (1)" src="https://github.com/user-attachments/assets/97c0a8e5-f421-46b0-a6b1-72098dbf354d" />
<img width="651" height="470.5" alt="Design 1 Pratt Truss - Joint Free Body Diagrams (1)" src="https://github.com/user-attachments/assets/fa9ff3a3-f3b9-4990-8e98-e08ed5563282" />

I started with a free-body diagram of the whole truss. Each truss carries 15 kN, so I put 2.5 kN on each interior bottom joint (B to F) and 1.25 kN on each end joint (A and G). One end has a pin and the other a roller. Since the loading is symmetric, each support carries half the load.
Using equilibrium, I found the reactions: 7.5 kN at each support for the live load, and about 7,668 N with self-weight included.
Next I drew a free-body diagram of each joint, starting at the supports and working inward. At each joint I used ΣFx = 0 and ΣFy = 0 to solve for the unknown member forces, then carried each answer to the next joint. I treated every member as tension at first, so a positive answer means tension and a negative answer means compression.
I used the method of sections to double-check the middle members (JK, CD, JD). Members AB and FG turned out to be zero-force members.

> 📄 **Member Force Analysis**

_Calculation in file at the bottom (Fig.1)_

I found the force in every member using the method of joints. I started at the supports and worked my way inward. I used T for tension and C for compression.
The results matched what I expected for a Pratt truss. The bottom chord and the diagonals are in tension, and the top chord and the verticals are in compression. The biggest force is 9.38 kN in compression, in the two middle top-chord members (JK and KL). AB and FG carry no force, and DK carries almost none.
Since the truss is symmetric, the left and right sides have the same forces. Adding the weight of the bridge itself raised every force by about 2%.

_Table 1: Member forces (kN). Generated with AI from my calculations._
<img width="575" height="300" alt="Screenshot_5-12-2026_35825_" src="https://github.com/user-attachments/assets/49f78d8f-4324-49b0-8c65-f6822b597f8a" />


> 📄 **Material and Cross-Section Selection**

I chose aluminum alloy 6061-T6 for the bridge because it is light. My goal is the lightest bridge possible. Mass = density × length × area, and the area I need is (F.o.S × F) / yield strength, where F.o.S = 2. So for the same load, the lightest material is the one with the lowest density divided by yield strength.
For 6061-T6, that ratio is 2710 / 241 ≈ 11. For A36 steel it is about 32, so aluminum gives a much lighter bridge for the same strength requirement.
Aluminum is also a common real-world choice for light bridges. It resists corrosion, and it is easy to find in tube sizes.
> 
_Table 2: Material and tube properties. Generated with AI from my calculations._
<img width="1271" height="127" alt="Screenshot_5-12-2026_35746_" src="https://github.com/user-attachments/assets/0b6a2e09-cc7a-42c3-b688-9958a4d3166b" />


> 📄 **Stress and Buckling Analysis**
_Calculation in file at the bottom (Fig.2 and Fig.3)_

I checked every member two ways: yield and buckling. Tension members only need the yield check. Compression members need both, and for those the smaller F.o.S is the one that counts. I used the forces that include the weight of the bridge.
Buckling is what limits this member, not yield. So its F.o.S is 2.75, which is above the 2.0 I needed.
I did the same checks on every member. Everything passes. The lowest F.o.S in the truss is 2.03, in member CJ (a 35 × 1.5 mm tube), and it still meets the 2.0 requirement.

_Table 3: Stress and buckling checks. Generated with AI from my calculations._
<img width="1388" height="301" alt="Screenshot_5-12-2026_35638_" src="https://github.com/user-attachments/assets/1675ee18-7973-4a1a-88a1-62297547311b" />


> 📄 **Deflection**
> _Calculation in file at the bottom (Fig.4)_

I found the vertical deflection at midspan (joint D) with the unit-load method. I put a 1 N load straight down at joint D and found the force in every member, called n. Then I added up (F × n × L) / (A × E) for all members, where F is the member force from the real loads, L is the length, A is the tube area, and E = 69,600 MPa.
I did this for every member group and added them up. The total midspan deflection is 13.95 mm, well under the 25 mm limit, so the design passes. The members near the middle of the truss contribute the most.

_Table 4: Deflection at midspan, unit-load method. Generated with AI from my calculations._
<img width="1275" height="355" alt="Screenshot_5-12-2026_483_" src="https://github.com/user-attachments/assets/af2f3991-07d4-444d-b007-1ff64e258caa" />


> 📄 **Total Mass**

_Calculation in File at the bottom (Fig.5)_
I found the mass of each tube size from its cross-sectional area and the density of aluminum (2,710 kg/m³):

mass per meter = A × density

mass = mass per meter × total length of that tube size

**Example (60 × 2 mm tube):**

-A = 364.4 mm² = 364.4 × 10⁻⁶ m²

-Mass per meter = 364.4 × 10⁻⁶ × 2,710 = 0.988 kg/m

-Total length = 12.8 m (JK, KL, IJ, LM at 2 m each, plus AH and GN at 2.4 m each)

-Mass = 0.988 × 12.8 = 12.64 kg

I did the same for the other two tube sizes and added them up. One truss has a mass of 34.32 kg, so the whole bridge (two trusses) is 68.65 kg. This counts the tubes only, not connections, bolts, or a deck.

_Table 5: Mass of the final design. Generated with AI from my calculations._
<img width="708" height="148" alt="Screenshot_5-12-2026_4838_" src="https://github.com/user-attachments/assets/58ebbaec-f9db-4fab-8f34-1533e795793b" />


> 📄 **Design Iterations**

I tried three tube designs on the same Pratt truss, all in 6061-T6 aluminum. I compared them on mass per truss and on the buckling F.o.S of JK, the member with the biggest compression force.
Iteration 1: every member 50 × 4 mm. This was my first design that passed buckling. Mass = 93.28 kg, JK buckling F.o.S = 2.82.
Iteration 2: every member 60 × 2 mm. A wider tube with a thinner wall gives about the same stiffness with less metal. Mass = 58.81 kg, JK buckling F.o.S = 2.81.
Iteration 3 (final): 60 × 2, 50 × 1.5, and 35 × 1.5 mm, matched to each member's load. Lightly loaded members don't need a big tube, so I used the smaller ones there. Mass = 34.32 kg, JK buckling F.o.S = 2.75.

The final design is 63% lighter than iteration 1 and 42% lighter than iteration 2, and JK still has a buckling F.o.S above 2.0. Iteration 3 is the only one I checked fully (every member, plus deflection). I compared iterations 1 and 2 on mass and the JK check only.

_Table 6: Design iterations (one truss). Generated with AI from my calculation_
<img width="709" height="166" alt="Screenshot_5-12-2026_491_" src="https://github.com/user-attachments/assets/8253165c-6545-488e-8ce7-94e53f6bafb2" />


> 📄 **Final Design and Recommendations**

My final design is a 12 m Pratt truss with 14 joints and 25 members, made of 6061-T6 aluminum tubes in three sizes (60 × 2, 50 × 1.5, and 35 × 1.5 mm). The bridge uses two identical trusses sitting 2.0 m apart.
The design meets every requirement. The lowest F.o.S is 2.03, in member CJ (buckling), which is above the 2.0 I needed. The midspan deflection is 13.95 mm, well under the 25 mm limit. The whole bridge has a mass of 68.65 kg, or 34.32 kg per truss.
A few members only just pass the F.o.S requirement: CJ at 2.03, BI at 2.08, and HI at 2.17. That means those tubes are close to the smallest ones that work, which is what I wanted for a light bridge.
> 
With more time, I would try tube sizes between the ones I used to cut more weight. I would also design the joints and connections, since my analysis assumed pin joints and counted tubes only, so real connections would add weight. I would check for buckling out of the plane of the truss and add bracing between the two trusses. Last, I would analyze the Warren truss and compare its mass to my Pratt design.

_Final Design Drawing_

<img width="455.5" height="480" alt="Design 1 Pratt Truss - Final Drawing (1)" src="https://github.com/user-attachments/assets/050a9eb7-fa4c-408b-8020-4e12ad8a561c" />


> 📄 **Download Files**
> 
> [AI Use Log (1).pdf](https://github.com/user-attachments/files/36002800/AI.Use.Log.1.pdf)
> 
> [Truss Bridge CALC 2.0.pdf](https://github.com/user-attachments/files/35906136/Truss.Bridge.CALC.2.0.pdf)



