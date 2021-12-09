# Overview

This page provides an overview of Midhun's contribution to the AESD Final Project

# Video Outline

Link to the Video: Click [here](https://drive.google.com/drive/folders/1Fp4UDTQmmplp46X-0QSFszK_pl09clTV?usp=sharing)

The video demonstrates:
* Setup of the Project with Server and Client interfacing
* Execution of program, demonstrating the client and server socket connection is successful
* Display of Temperature Values received from Server updating on LCD continuously
* Verifying the LED connected to the client is turned on/off based on a set threshold temperature value
* Contributions from Midhun to the final project and Challenges faced while implementing the project

## Challenges

My most difficult challenge when implementing this project were:
* Implementing the GPIO driver with libgpiod
* Using Wiringpi package to interface LCD. [ The Wiring pi package is deprecated and I have referred a lot of resources from the internet but they did not have a clear explanation. Finally, I took a previous patch from the busybox 20.02 version and included those files on my project)
* Removing all the dependencies which Wiring pi files have and including them in my final project. 

## Lessons Learned
* Client Socket implementation and also including multiple packages into the buildroot system
* Using libgpiod for gpio driver interface
* Getting to know about wiringpi package and using it without a built-in package library
