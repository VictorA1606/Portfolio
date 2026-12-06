---
layout: Portfolio
title: Automobile Air-Conditioning System
description: Converting a car A/C system from R-134a to R-1234yf at the same cooling load
featured: true   # change to true to always show this project on your home page
image: <img width="837" height="503" alt="Screenshot_5-12-2026_223616_www bing com" src="https://github.com/user-attachments/assets/df850e1b-9e8e-4aa8-9941-71dc591a8c62" />
imagealt: Vapor-compression refrigeration cycle with compressor, condenser, expansion valve and evaporator
---

> **Objective**

An automobile air-conditioning system currently running on R-134a is redesigned to use R-1234yf. The new system has to deliver the same 6.50 kW of evaporator cooling at the same evaporator and condenser temperatures. Holding those fixed isolates what changes because of the refrigerant alone.

> **System and Assumptions**
 
The system is a standard vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4) and evaporator (4 → 1).
 
| Parameter | Value |
|---|---|
| Evaporator cooling capacity, Qe | 6.50 kW |
| Evaporator saturation temperature, Te | 5 °C |
| Condenser saturation temperature, Tc | 50 °C |
| Compressor isentropic efficiency, ηc | 0.75 |
| Compressor inlet | Saturated vapor (0 K superheat) |
| Condenser outlet | Saturated liquid (0 K subcooling) |
| Expansion valve | Isenthalpic, h4 = h3 |
- No pressure losses in the evaporator, condenser, or lines

 
> **Property Data**
 
R-134a values are the baseline given in the project handout. All R-1234yf values come from the supplied R-1234yf property tables (ASHRAE 2025 Fundamentals saturation data and Chemours Opteon YF superheated data).

_[R1234yf_Property_Tables.pdf](https://github.com/user-attachments/files/35926971/R1234yf_Property_Tables.pdf)_

 
> **Part A: Operating Pressures**
_ Calculations at the bottom_
<img width="1283" height="555" alt="Part A" src="https://github.com/user-attachments/assets/d8d03ca4-8e4d-4279-b715-e67cdfc11718" />

 
| Quantity | Value |
|---|---|
| Evaporator pressure, P1 = Psat(5 °C) | 3.731 bar |
| Condenser pressure, P2 = Psat(50 °C) | 13.023 bar |
| Pressure ratio, P2/P1 = 13.023 / 3.731 | 3.49 (R-134a: 3.64) |
 
> **Part B: Thermodynamic States**
<img width="1310" height="1085" alt="Part B" src="https://github.com/user-attachments/assets/69ec3b29-e60c-4979-8382-aa6cef7bd2cc" />

<img width="1090" height="164" alt="Part B continued" src="https://github.com/user-attachments/assets/a30fde79-6dea-4409-850b-0b222f8b95e7" />
 
> **R-1234yf State Table**
 
| State | Description | P (bar) | T (°C) | h (kJ/kg) | Other |
|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | s = 1.5987 kJ/kg·K, v = 0.048235 m³/kg |
| 2s | Wet mixture | 13.023 | 50 | 388.59 | s = 1.5987 kJ/kg·K, x = 0.9722 |
| 2 | Superheated vapor | 13.023 | 53.1 | 395.95 | |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | |
| 4 | Two-phase mixture | 3.731 | 5 | 269.85 | x = 0.396 |
 
> **Part C: R-1234yf Performance**
<img width="876" height="493" alt="Part C" src="https://github.com/user-attachments/assets/562cce03-62f9-43cb-80a5-bda4c7617181" />
 
| Quantity | Calculation | Result |
|---|---|---|
| Refrigeration effect, qe | 366.52 − 269.85 | 96.67 kJ/kg |
| Mass flow rate, ṁ | 6.50 / 96.67 | 0.06724 kg/s |
| Compressor power, Wc | (0.06724)(395.95 − 366.52) | 1.98 kW |
| Cooling COP | 6.50 / 1.979 | 3.28 |
| Condenser heat rejection, Qc | 6.50 + 1.979 | 8.48 kW |
| Inlet volume flow, V1 | (0.06724)(0.048235)(3600) | 11.68 m³/h |
 
> **Comparison: R-134a vs R-1234yf**
 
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
 
<img width="805" height="401" alt="Part D" src="https://github.com/user-attachments/assets/e2186b59-fe15-467b-8012-878350c2bd84" />
 
> **Engineering Discussion**
 
Even though the cooling load and temperatures stayed the same, switching to R-1234yf changes a lot about the system. Each kilogram of R-1234yf picks up about 25% less heat than R-134a (96.67 vs 129.20 kJ/kg), so the system has to move about 34% more refrigerant (0.05031 to 0.06724 kg/s) to get the same 6.50 kW of cooling. The volume of vapor going into the compressor only goes up about 15% (10.19 to 11.68 m³/h) because R-1234yf vapor is denser. This means the compressor has to be about 15% bigger or run about 15% faster. The compressor also uses about 11% more power (1.79 to 1.98 kW), so the COP drops about 10% (3.63 to 3.28), which makes the system less efficient. 

On the other hand, the condenser only has to get rid of about 2% more heat (8.29 to 8.48 kW), and the pressures barely change, so the condenser, hoses and seals can mostly stay the same. The main parts that need to change are the compressor, which needs to be bigger or faster, and the expansion valve, which needs to be resized to let more refrigerant through. One interesting result was that for R-1234yf, the ideal compressor exit lands inside the vapor dome, and the actual exit is only about 3 °C above saturation. That is a small margin, so a real system would need some extra superheat at the compressor inlet to make sure no liquid gets into the compressor.
 
> **Limitations**
 
This analysis did not account for pressure losses, suction superheat, liquid subcooling, or variable compressor speed, all of which are present in an actual vehicle system. A real conversion would also need to consider lubricant compatibility and the mild flammability of R-1234yf. Despite its limitations, the comparison clearly shows how much changing only the refrigerant affects the system's operation and component sizing.
