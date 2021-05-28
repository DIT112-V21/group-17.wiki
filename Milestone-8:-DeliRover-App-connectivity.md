## Description

For this milestone the car should be connected to the android app in order to control the car through the app. 
## Functional Requirements
1. The android app shall be connected to the smart-car.
1. The connection that been implemented and established should allow data transfer between the car and the android app
1. The mailman should be informed when the connection is established
1. The app should inform the mailman when the connection is lost
1. The android app shall receive data from the smart car.
1. The smart car shall respond to the commands/data it receives via the MQTT connection.
1. The app should provide access to command the car to move or to stop
1. The app should provide access to the camera sensor
## Non-Functional Requirements:
1. The time it takes to connect the smart car with the android app shall not exceed 50 seconds.
1. The button to control the car should be in the corresponding position order
1. The camera view should be above the buttons

## Assumptions
1. The MQTT connection between the car and the app is already implmented in both

## Scenario

1. the mailman accesses manual cotrol feature
1. The app connects to the car throgh MQTT broker
1. The mailman moves the car using direction buttons
1. the mailman stops the car
1. The mailman exits the control screen
1. The MQTT connetion is lost


