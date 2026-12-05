---
layout: project
title: Truss Bridge
description: Constructing a Working Bridge
technologies:
  - Fusion360
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/large-steel-bridges.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

> 📄 ** Introduction: ** 
For my ENGRD 2020 Class (Statics and Mechanics of Solids), I was tasked with designing and optimizing a lightweight pedestrian truss bridge intended to span a narrow gorge in Ithaca, New York. My objective was to develop a structurally safe, stable, and material-efficient bridge while minimizing its overall weight.
The bridge carries a 30 kN pedestrian load shared by two identical trusses (15 kN each) and had to meet a minimum factor of safety of 2.0 and a maximum vertical deflection of 25 mm.
Throughout this project, I applied principles of engineering statics, structural mechanics, and material selection to determine a suitable truss configuration, analyze internal member forces, and optimize cross-sectional dimensions. I chose a Pratt truss with 14 joints and 25 members, calculated member forces using the method of joints and sections, and selected 6061-T6 aluminum tubes sized for stress and buckling. I then compared design iterations to reduce weight and checked the final design, including self-weight.
The final bridge has a mass of 68.65 kg, a lowest factor of safety of 2.03, and a deflection of 13.95 mm, within the 25 mm limit.


> 📄 ** Initial Sketches: ** 
image: /assets/images/initial-design.png.jpg
> I chose the Pratt truss because of its ability to distribute vertical loads efficiently. Its longer diagonal members are primarily in tension, while its shorter vertical members are primarily in compression. This helps reduce the risk of buckling and allows for smaller member dimensions where possible. A Warren Truss Design wasn't considered for this project.

This is how I solved the problem:

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 500)
plt.plot(x, np.sin(x), label="sin(x)")
plt.plot(x, np.cos(x), label="cos(x)")
plt.legend()
```

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.


