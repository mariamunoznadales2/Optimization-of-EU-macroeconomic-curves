# Optimising Macroeconomic Dynamics in the European Economy  
### A mathematical simulation using Calculus of Variations and Optimal Control

## Overview

This repository contains the complete development of an academic simulation aimed at analysing the joint behaviour of GDP growth and household consumption growth in the European Union.  
The project applies advanced optimisation techniques, specifically **Calculus of Variations** and **Optimal Control Theory**, to study how both variables interact over time and how these interactions influence saving dynamics.

The work was carried out as part of the course *Techniques of Optimisation and Control* in the Mathematical Engineering degree at Universidad Alfonso X el Sabio.

The repository includes:

- **Full academic report** with mathematical derivations  
  *(file: `CASO 1 MMN.pdf`)*
- **ECB Occasional Paper reference** used for the economic interpretation  
  *(file: `A strategic view on the economic and inflation environment in the euro area.pdf`)*

This project is an **academic, illustrative simulation**. Its purpose is to demonstrate how mathematical modelling can be applied to macroeconomic variables, not to forecast real-world economic performance.



## Purpose of the Project

The goal is to construct and analyse optimal trajectories for:

- \( x(t) \): Quarterly GDP growth  
- \( y(t) \): Quarterly household consumption growth  

The analysis focuses on:

1. Determining the **optimal curves** that minimise a functional representing the variation in the household saving rate.  
2. Identifying key macroeconomic points, including:  
   - The *intersection point* where GDP and consumption growth coincide,  
   - The *moment of minimum distance* between both trajectories.  
3. Formulating and solving an **optimal control problem** with two policy instruments affecting GDP and consumption dynamics.



## Methodology

### 1. Calculus of Variations

The first part of the project defines a functional based on GDP and consumption growth and their derivatives.  
Using the Euler–Lagrange equations, the optimal trajectories for both variables are obtained analytically.

Boundary conditions determine the integration constants, while non-linear parameters are found numerically using the **Newton–Raphson method** (Python code included in the report).

This results in:

- Closed-form expressions for the optimal functions \( x(t) \) and \( y(t) \)  
- Identification of the intersection point \( t^\* \)  
- Identification of a second point where the curves are closest without intersecting



### 2. Optimal Control Problem

The model is extended by introducing two control variables:

- \( u(t) \): influencing GDP dynamics  
- \( v(t) \): influencing consumption dynamics  

Using the Pontryagin Maximum Principle, the Hamiltonian is constructed, the costate equations are solved, and optimal controls are derived.

The solution provides:

- Optimal control laws  
- The optimal path of GDP and consumption under these controls  
- A policy-oriented interpretation of how each control must evolve to meet macroeconomic targets



## Use of ECB Economic Analysis

The economic interpretation of the mathematical results draws on insights from the **ECB Occasional Paper No. 371 (2025)**.

The report highlights how households’ and firms’ inflation expectations affect:

- Consumption  
- Saving behaviour  
- Price setting  
- Investment decisions  

Key points incorporated into this project include:

- Consumer expectations have become **less anchored**, which increases volatility in consumption behaviour.  
- Consumption reacts more rapidly than production to uncertainty.  
- Joint optimisation of GDP and consumption trajectories is essential during periods of geopolitical instability.  

These insights strengthen the justification for:

- Using two independent control variables  
- Analysing synchronisation and divergence between GDP and consumption growth  
- Interpreting the intersection and minimal-distance points within the context of saving capacity and macroeconomic stability



## What This Project Demonstrates

This academic simulation illustrates:

- How mathematical engineering tools can be applied to macroeconomic systems  
- The use of numerical optimisation techniques (Newton–Raphson) for economic modelling  
- The formulation and resolution of an optimal control problem in a policy-relevant setting  
- The translation of mathematical solutions into economically meaningful insights  

It presents a complete workflow integrating:

1. Theoretical modelling  
2. Analytical derivation  
3. Numerical computation  
4. Economic interpretation  


## Repository Structure
/project-root

│── README.md ← You are here

│── CASO 1 MMN.pdf

│── A strategic view on the economic and inflation environment in the euro area.pdf





## Author

**María Muñoz Nadales**  
Mathematical Engineering — Universidad Alfonso X el Sabio  
Project completed for the course *Techniques of Optimisation and Control*


