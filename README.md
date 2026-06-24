# Lock 'n' Breathe – Alcohol Detection and Engine Locking System

## Overview

Lock 'n' Breathe is an embedded vehicle safety system designed to prevent drunk driving by detecting alcohol concentration in a driver's breath before vehicle ignition.

## Problem Statement

Drunk driving is one of the major causes of road accidents. Traditional enforcement methods rely on manual intervention and cannot provide continuous monitoring. This project aims to provide an automated and preventive solution.

## Features

* Alcohol detection using MQ-3 sensor
* Automatic engine locking mechanism
* Multi-level alcohol classification
* GPS-based location tracking
* LCD status display
* Buzzer alerts
* SD card event logging
* ThingSpeak IoT integration
* Keypad-based emergency override

## Hardware Components

* Arduino Uno R4 Wi-Fi
* MQ-3 Alcohol Sensor
* GPS Module (NEO-6M)
* Relay Module
* LCD Display
* Buzzer
* SD Card Module
* Keypad

## Software Used

* Arduino IDE
* ThingSpeak IoT Platform

## Working

The system detects alcohol concentration from the driver's breath and classifies it into safe, low, medium, or high levels. Depending on the detected level, the system either allows ignition, requests password-based authorization, or locks the engine while generating alerts and logging events.

## Project Structure

* Source Code (.ino)
* Project Report
* Documentation

## Team Members
* Saraswathi Thanusha
* Niharika Yarramsetty
* Ananya Jaiswal
* Samiran Saha
* Akshat Agrawal
* AV Spoorthi
  

## Future Scope

* Mobile application integration
* Face recognition-based authentication
* Enhanced sensor accuracy
* Vehicle speed monitoring under emergency override

