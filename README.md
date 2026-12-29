# LASER-Rocket-Team-Power-Board

## Overview
Repo for the avionics power board of Liverpool High-Power Rocketry team, designed for the PL-27 rocket.

<p align="center">
  <img src="resources/PowerBoardPCB.png" width="500"/>
  <br/>
  <em>Altium 3D view of PCB - Front</em>
</p>

The board features an STM32G0 responsible for power monitoring via a MAX17205G Fuel Gauge IC and controlling the 5 V and 3.3 V output rails. It communicates with the other avionics subsystems via CAN bus and features numerous safety considerations, such as screw switches for arming, integrated fuses and polarity protection. Additionally USB and SWD headers are present for programming and debug, which are paired with power multiplexers to ensure seamless switch over if powered externally.
