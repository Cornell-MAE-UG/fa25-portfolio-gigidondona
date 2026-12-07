---
layout: project
title: Boat Heel Feedback Control
description: Study how to incorporate a PD controller to keep the boat flat with wave input
technologies: system analysis 
image: /assets/images/IMG_8646.JPG
math: true
---

## 1. Project overview

My group decided to study simplified boat heeling when waves come at it sideways. The entire analysis contains ODEs, state space, transfer functions, Bode plots, a passive design, and a PD controller analysis. 

My part was to design a proportional-derivative (PD) controller to command the mass position. The mass moves to oppose the heel angle of the boat as the waves hit (simplified sinusoidal input). 

I changed the x(t) equation so that it is made of Kd and Kp, to make sure that the mass follows the right path. In this equation, the proportional term Kp generates a restoring moment that helps oppose the heel angle, while the derivative term Kd helps generate a moment opposing the rolling velocity of the boat. 

After this, we can rewrite the governing equation and the transfer function. The point was to compare the system (boat) angle to the original simulation as we add the proportional term and the derivative term, and then both together. We then observed that the boat stabilizes really well once both terms are implemented into the equation. We also looked into different values and came up with an example design. 


## 2. Final Project Conclusion 

This exercise allowed us to better understand this system and its reaction to external output. Of course, this analysis is simplified, and we would have to take into consideration other forces and directions to have a complete overview. Also, for the mass correction, we are missing the reactivity and the reality of a motor-driven system. 

However, our study is a good approximation, and the results still show how active feedback control can significantly improve sailboat stability and reduce rolling under periodic wave disturbances.
