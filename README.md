# Tiltorotor Mechanical design

<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/img/samolot.png">
</a>
*click for animation to play*

## Rules
1. Thou shall not steal
2. Thou shall listen to da boss
3. Nie łamać konstytucji III Rzeczpospolitej Polskiej

## Assumptions:
#### 1. No single part shall be longer than 1.5meters

  It gets hard to handle elements longer than 1 meter. Additionaly it's really hard to transport them. (Who has partaken in building Modułowa Przestrzeń Badawcza knows ;) )

#### 2. Using long curing, toxic, volatile chemicals shall be minimized.
  We share one space with the rest of Integra, and don't any form of fume extractor.

## Tools used
- Github
- XFLR5
- AVL
- SOLIDWORKS
- coś z cfd jakiś ansys albo openFOAM ale to potem
- Excel: https://aghedupl-my.sharepoint.com/:x:/g/personal/gladyszymon_student_agh_edu_pl/IQAjHLhgu4upSJNGXPfSpfugAWqesie8tG2Nlbl-DN3BQ8o?e=WeLeT4

## Design requirements
Kinda eyeballed but wtv
| Lp.    | Requirement | Value |
| -------- | ------- | ------- |
| 1.   | MTOW    |4 kg
| 2. | max payload weight    |- kg
| 3.    | $v_{stall}$    | 9 $\frac{m}{s}$
| 4.    | $v_{cruise}$    | 13 $\frac{m}{s}$
| 5.    | $v_{max}$    | 30 $\frac{m}{s}$

## Mission profile
                          cruising
                          _______
                          |     |
                          |     |
    vertical take off    _|     |_  vertical landing
It starts, it flies, it goes down.
Dropping off some kind of payload is not being considered for now.

Assuming:

- Chord = 0.3m
- *v* = 1.5111 × 10<sup>-5</sup> $\frac{m^2}{s}$


| Lp.    | Speed | Value |Reynold's number |
| -------- | ------- | ------- |------- |
| 1.   | $v_{stall}$    |9  $\frac{m}{s}$| 208 457
| 2. | $v_{cruise}$    |13 $\frac{m}{s}$| 301 105
| 3.    | $v_{max}$    | 30 $\frac{m}{s}$| 694 858





## Design details
- Tail: inverse V
- Tail tilt angle: -0.5°
- Tail to wing distance: 1,1m
- Tail airfoil: NACA0010
- Wingspan: 1.75m
- Sweep: 0°
- Airfoil: E216 (http://airfoiltools.com/airfoil/details?airfoil=e216-il)
- Wingshape: rectangular
- Wing Aspect ratio: 5
- MAC: 0.35m
- dihedral: 3°
- wing incidence 2°

## Analysis

 - XNP: 0.1938 m
 - CoG.x =  0.1063 m

SM = $\frac{0.1938-0.1063}{0.35}$ &approx; 26,3%

----
<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/Cm(Alpha).png" width="100vw">
</a>
<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/CL(Alpha).png" width="100vw">
</a>
<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/CLCD(Alpha).png" width="100vw">
</a>

Cm equals ~0 fir ~0°<br>
Slope Cm(alpha) < 0 - yeeyyy stability<br>
CL(~0°) > 0 - plane should fly<br>
CL/CD(~0°) blisko piku - yeyyy eficiency

---
<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/locus_-2_late.png" width="200vw">
</a>
Example root locus figure (lateral)

Looks as it should. The positive half-plane points close to the axis, nice

<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/locus_-2_longi.png" width="200vw">
</a>
Example root locus figure (longitudinal)

Could be better, but at least all the roots have negative real part.

<a href="https://shattereddisk.github.io/rickroll/rickroll.mp4">
<img src="resources/Analysis/response_-2_longi_mode2_u.png" width="200vw">
</a>
Example time response figure (longitudinal mode 2)

Nice, sub 1 second response.
