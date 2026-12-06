---
layout: project
title: Automobile Air-Conditioning System
description: Converting a car A/C system from R-134a to R-1234yf at the same cooling load
technologies:
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/car-ac-controls.png
imagealt: Car dashboard A/C control knob and temperature display
---
 
> 📄 **Introduction**
 
For my MAE 2210 class (Thermodynamics), I was tasked with redesigning an automobile air-conditioning system to use R-1234yf instead of R-134a. My objective was to find out what changes in the system when only the refrigerant is swapped, while the cooling job stays exactly the same.
The system had to deliver the same 6.50 kW of evaporator cooling, with the evaporator held at 5 °C and the condenser at 50 °C for both refrigerants. The R-134a system was given as a baseline, and I used the supplied R-1234yf property tables to work out the new system.
Throughout this project, I applied the first law, isentropic compressor efficiency, and property-table interpolation to find the operating pressures, the four thermodynamic states, and the performance of the new system. I then compared every result against the R-134a baseline.
The R-1234yf system needs 33.7% more refrigerant mass flow and a compressor with about 15% more displacement. It uses 10.6% more compressor power, and its COP drops from 3.63 to 3.28.
 
 
> 📄 **System and Assumptions**
 
The system is a standard vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4) and evaporator (4 → 1). I used the same design conditions for both refrigerants, and I assumed no pressure losses in the evaporator, condenser, or lines.
 
| Parameter | Value |
|---|---|
| Evaporator cooling capacity, Qe | 6.50 kW |
| Evaporator saturation temperature, Te | 5 °C |
| Condenser saturation temperature, Tc | 50 °C |
| Compressor isentropic efficiency, ηc | 0.75 |
| Compressor inlet | Saturated vapor (0 K superheat) |
| Condenser outlet | Saturated liquid (0 K subcooling) |
| Expansion valve | Isenthalpic, h4 = h3 |
 
 
> 📄 **Property Data**
 
R-134a values are the baseline given in the project handout. All R-1234yf values come from the supplied R-1234yf property tables (ASHRAE 2025 Fundamentals saturation data and Chemours Opteon YF superheated data). Since 5 °C and 50 °C are exact rows in the temperature table, the saturation properties did not need interpolation.
 
_[R1234yf_Property_Tables.pdf](https://github.com/user-attachments/files/35926971/R1234yf_Property_Tables.pdf)_
 
 
> 📄 **Operating Pressures**
 
_Calculation below (Fig.1)_
 
I read the evaporator and condenser pressures straight from the R-1234yf saturated temperature table at 5 °C and 50 °C. The pressure ratio came out to 3.49, slightly lower than the 3.64 for R-134a, so the compressor works across a smaller pressure jump.
 
<img width="1283" height="555" alt="Part A" src="https://github.com/user-attachments/assets/d8d03ca4-8e4d-4279-b715-e67cdfc11718" />
 
_Table 1: Operating pressures. Generated with AI from my calculations._
 
| Quantity | Value |
|---|---|
| Evaporator pressure, P1 = Psat(5 °C) | 3.731 bar |
| Condenser pressure, P2 = Psat(50 °C) | 13.023 bar |
| Pressure ratio, P2/P1 = 13.023 / 3.731 | 3.49 (R-134a: 3.64) |
 
 
> 📄 **Thermodynamic States**
 
_Calculation below (Fig.2)_
 
I found the four states of the cycle in order. State 1 is saturated vapor at 5 °C and state 3 is saturated liquid at 50 °C, both read from the table. State 4 has the same enthalpy as state 3 because the expansion valve is isenthalpic, which gave a quality of 0.396.
For state 2s, I set the entropy equal to s1 at the condenser pressure. At 50 °C, s1 = 1.5987 falls between sf = 1.2312 and sg = 1.6092, so the isentropic exit lands inside the vapor dome instead of the superheated region. I used the quality to get h2s = 388.59 kJ/kg, then applied the 0.75 compressor efficiency to get h2 = 395.95 kJ/kg. That is above hg at 50 °C, so the actual exit is superheated, and I interpolated the 13 bar superheated table to get T2 = 53.1 °C.
 
<img width="1310" height="1085" alt="Part B" src="https://github.com/user-attachments/assets/69ec3b29-e60c-4979-8382-aa6cef7bd2cc" />
 
<img width="1090" height="164" alt="Part B continued" src="https://github.com/user-attachments/assets/a30fde79-6dea-4409-850b-0b222f8b95e7" />
 
_Table 2: R-1234yf state table. Generated with AI from my calculations._
 
| State | Description | P (bar) | T (°C) | h (kJ/kg) | Other |
|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | s = 1.5987 kJ/kg·K, v = 0.048235 m³/kg |
| 2s | Wet mixture | 13.023 | 50 | 388.59 | s = 1.5987 kJ/kg·K, x = 0.9722 |
| 2 | Superheated vapor | 13.023 | 53.1 | 395.95 | |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | |
| 4 | Two-phase mixture | 3.731 | 5 | 269.85 | x = 0.396 |
 
 
> 📄 **System Performance**
 
_Calculation below (Fig.3)_
 
Using the state enthalpies, I found the refrigeration effect, then the mass flow needed for 6.50 kW of cooling. From there I found the compressor power, COP, condenser heat rejection, and the volume flow entering the compressor.
 
<img width="876" height="493" alt="Part C" src="https://github.com/user-attachments/assets/562cce03-62f9-43cb-80a5-bda4c7617181" />
 
_Table 3: R-1234yf performance. Generated with AI from my calculations._
 
| Quantity | Calculation | Result |
|---|---|---|
| Refrigeration effect, qe | 366.52 − 269.85 | 96.67 kJ/kg |
| Mass flow rate, ṁ | 6.50 / 96.67 | 0.06724 kg/s |
| Compressor power, Wc | (0.06724)(395.95 − 366.52) | 1.98 kW |
| Cooling COP | 6.50 / 1.979 | 3.28 |
| Condenser heat rejection, Qc | 6.50 + 1.979 | 8.48 kW |
| Inlet volume flow, V1 | (0.06724)(0.048235)(3600) | 11.68 m³/h |
 
 
> 📄 **Comparison with R-134a**
 
_Calculation below (Fig.4)_
 
I compared every R-1234yf result against the R-134a baseline using percent change. The two refrigerants' tables use different reference states, so absolute enthalpies like h2 can't be compared directly. Only enthalpy differences, like qe and h2 − h1, are compared.
 
_Table 4: R-134a vs R-1234yf. Generated with AI from my calculations._
 
| Parameter | R-134a | R-1234yf | % Change |
|---|---|---|---|
| Evaporator pressure, P1 (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure, P2 (bar abs) | 13.189 | 13.023 | −1.3% |
| Pressure ratio, P2/P1 | 3.64 | 3.49 | −4.1% |
| Refrigeration effect, qe (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Compressor work per kg, h2 − h1 (kJ/kg) | 35.56 | 29.43 | −17.2% |
| Compressor discharge enthalpy, h2 (kJ/kg) | 286.22 | 395.95 | n/a * |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.28 | −9.6% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Suction specific volume, v1 (m³/kg) | 0.05625 | 0.048235 | −14.2% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Displacement ratio, Vd / Vd,134a | 1.000 | 1.146 | +14.6% |
| Expansion valve outlet quality, x4 | 0.329 | 0.396 | +0.067 |
| Isentropic discharge state 2s | Superheated | Wet mixture (x = 0.972) | |
 
_* Not compared because the two tables use different reference states._
 
<img width="805" height="401" alt="Part D" src="https://github.com/user-attachments/assets/e2186b59-fe15-467b-8012-878350c2bd84" />
 
 
> 📄 **Engineering Discussion**
 
Even though the cooling load and temperatures stayed the same, switching to R-1234yf changes a lot about the system. Each kilogram of R-1234yf picks up about 25% less heat than R-134a (96.67 vs 129.20 kJ/kg), so the system has to move about 34% more refrigerant (0.05031 to 0.06724 kg/s) to get the same 6.50 kW of cooling. The volume of vapor going into the compressor only goes up about 15% (10.19 to 11.68 m³/h) because R-1234yf vapor is denser. This means the compressor has to be about 15% bigger or run about 15% faster. The compressor also uses about 11% more power (1.79 to 1.98 kW), so the COP drops about 10% (3.63 to 3.28), which makes the system less efficient.
 
On the other hand, the condenser only has to get rid of about 2% more heat (8.29 to 8.48 kW), and the pressures barely change, so the condenser, hoses and seals can mostly stay the same. The main parts that need to change are the compressor, which needs to be bigger or faster, and the expansion valve, which needs to be resized to let more refrigerant through. One interesting result was that for R-1234yf, the ideal compressor exit lands inside the vapor dome, and the actual exit is only about 3 °C above saturation. That is a small margin, so a real system would need some extra superheat at the compressor inlet to make sure no liquid gets into the compressor.
 
 
> 📄 **Limitations and Recommendations**
 
This analysis did not account for pressure losses, suction superheat, liquid subcooling, or variable compressor speed, all of which are present in an actual vehicle system. A real conversion would also need to consider lubricant compatibility and the mild flammability of R-1234yf. Despite its limitations, the comparison clearly shows how much changing only the refrigerant affects the system's operation and component sizing.
 
 
> 📄 **Download Files**
> [R1234yf_Property_Tables.pdf](https://github.com/user-attachments/files/35926971/R1234yf_Property_Tables.pdf)
 
