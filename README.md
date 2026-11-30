# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## Name:Arjun M
## Reg no.: 26017171
## Date : 08/10/2026

## AIM
   To construct a precise 2D CAD/engineering 
drawing of the symmetric mechanical flange profile 
using standard drafting primitives (circles, tangent 
lines, fillets, and arrayed features) according to the 
specified dimensions.
 
## REQUIREMENTS
 Software/Tools: 
                        Computer-Aided Design (CAD) software 
(e.g., AutoCAD, SolidWorks 2D Drafting, or DraftSight) 
OR standard manual drafting tools (Drawing Board, 
T-square, Set Squares, Compass, French Curves, 
Scale, and Pencils). 
Commands / Drafting Primitives Used: 
          `LINE` (Centerlines, tangents, offsets) 
          `CIRCLE` (Center-Radius) 
          `OFFSET` / `PARALLEL LINE` 
          `FILLET` (Tangent arcs) 
          `TRIM` (Cleaning unwanted lines) 
           `ARRAY` / `POLAR ARRAY` (Slot creation) 
 
 ## PROCEDURE
 Step 1: Set Up Reference Axes & Base Grid 
 
1. Draw primary vertical and horizontal centerline axes 
intersecting at the origin 
(0, 0)
. 
50𝑚𝑚
2. Offset the main vertical centerline to the left and right 
by  
to establish parallel centerlines at  
and 
�
� =+ 50
60𝑚𝑚
. 
�
� =− 50
3. Offset the main horizontal centerline up and down by 
to establish horizontal lines at  
�
� =+ 60
𝑦 =− 60
. 
4. Mark the 6 outer hole centers: 
Top-left:  (− 50,60)
Top-right:  (50, 60)
Middle-left:  
(− 70,0)
(offset  
20𝑚𝑚
and 
further left from 
�
� =− 50
) 
Middle-right:  
�
� =+ 50
) 
(70, 0)
(offset  
Bottom-left:  (− 50,− 60)
Bottom-right:  (50, − 60)
20𝑚𝑚
Step 2: Draw Central Geometry 
1. From center origin 
(0, 0)
: 
further right from 
* Draw the innermost circle with radius **
𝑅16
𝑅32
**. 
* Draw concentric reference circles with radii **
**, and **
𝑅21
𝑅40
**. 
2. Construct the central web pattern: 
* Draw vertical parallel offset lines at  
�
� =± 3
**, **
(total gap 
width 
6𝑚𝑚
) through the center. 
* Construct 6 radial slots/spokes within the annular 
region between **
𝑅21
** and **
𝑅32
**.
  <img width="532" height="440" alt="image" src="https://github.com/user-attachments/assets/8945d8ab-120a-4087-9d9c-34268fe106c9" />

  Step 3: Construct Outer Circular Features 
1. Hole Circles: 
Draw circles of radius **
𝑅15
center points. 
2. Outer Bosses: 
* At top-left 
(− 50,60)
(− 50,− 60)
, top-right 
, and bottom-right 
(50, 60)
** at all 6 outer 
, bottom-left 
(50, − 60)
, draw outer 
arcs of radius **
𝑅21
* At middle-left  
**. 
(− 70,0)
and middle-right 
outer concentric circles of radius **
𝑅20
**. 
(70, 0)
, draw 
 
 
 
Step 4: Connect Tangent Lines & Fillets 
 
1. Outer Straight Tangents: 
                                Draw straight line segments tangent 
to the outer arcs connecting: 
 
 
* Top-left arc ( ) to middle-left arc ( ). 𝑅21 𝑅20
 
 
* Bottom-left arc ( ) to middle-left arc ( ). 𝑅21 𝑅20
 
 
* Top-right arc ( ) to middle-right arc ( ). 𝑅21 𝑅20
 
 
* Bottom-right arc ( ) to middle-right arc ( ). 𝑅21 𝑅20
 
 
 
 
2. Top & Bottom Inner Fillets: 
                   Create internal tangent fillets of radius **𝑅20
** connecting the top-left arc ( ) and top-right arc ( 𝑅21
), resting smoothly against the central ** ** 𝑅21 𝑅40
boundary. 
 
�
�20
Create identical **
bottom connecting the bottom-left arc (
bottom-right arc (
** internal fillets at the 
) and 
�
�21
𝑅21
). 
<img width="488" height="441" alt="image" src="https://github.com/user-attachments/assets/5e2c5cc6-0606-437b-8e9e-6bd52d06d48c" />

Step 5: Final Cleanup & Dimensioning 
1. Trim all overlapping construction geometry to leave a 
clean outer boundary and inner features. 
2. Apply centerlines, dimensions, hatch/shading, and 
radius annotations matching the technical drawing. 

<img width="325" height="326" alt="Screenshot 2026-11-29 141538" src="https://github.com/user-attachments/assets/421d9dbd-a8a0-46a5-8f90-2fa006a88ee8" />



 ## OUTPUT
 <img width="562" height="422" alt="image" src="https://github.com/user-attachments/assets/df7f78b5-afbf-4f9d-80e5-ba980d1fa03f" />


 <img width="528" height="372" alt="image" src="https://github.com/user-attachments/assets/91c25d7e-6c36-4bc0-9eaf-7c609dcc1ee4" />


 RESULT: 
Thus the given sketch is drawn and drafted 
using fusion 360 tool
 ## RESULT
Thus the given sketch is drawn and drafted 
using fusion 360 tool
