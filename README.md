# Enhancing Emergency Response and Traffic Management in Oman using IoT

A smart-city IoT prototype that gives emergency vehicles (ambulance, police, fire) priority at traffic lights and warns other drivers early, so they can make space before the vehicle arrives.

## The problem
- Traffic congestion in Muscat delays emergency response.
- Colour-blind drivers can struggle to tell traffic light colours apart.
- Drivers with hearing difficulties, or who are listening to music or using their phones, can miss sirens and horns.

## The solution
When an emergency vehicle activates its siren, it sends an RF signal ahead to the traffic light. The intersection then:
1. Turns on a **blue emergency light** and holds the other directions at red.
2. Shows a **"MOVE OUT"** message on LCD screens.
3. Sounds a **buzzer**, for drivers who cannot see the signal well.
4. Logs the event (date and time) to the cloud with **ThingSpeak**.

Visual, sound and text alerts together make the warning accessible to more drivers.

## System overview
| Module | Main parts |
|---|---|
| **Emergency vehicle** | Arduino Uno, 433 MHz RF transmitter, GPS (NEO-6M), siren button, battery |
| **Traffic light** | Arduino Mega, 433 MHz RF receiver, ESP8266 Wi-Fi, 16x2 LCD, buzzer, red/yellow/green/blue LEDs |
| **Cloud** | ThingSpeak channel for event logging |

The prototype is a scaled model of a Muscat-style intersection, roundabout and exit, built to demonstrate the full flow.

## Contents
- `docs/Presentation.pptx`: project slides (problem, design, connection tables, circuits, flow charts, implementation)
- `media/`: prototype photos and the ResQ concept infographic (Arabic and English)

## Notes
- Source code is not published in this repository.
- Developed as a Networking diploma course project (Smart City domain), 2025.
