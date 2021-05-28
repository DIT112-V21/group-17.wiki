## Description

For this milestone the car should be connected to the android app in order to control the car through the app. 
## Functional Requirements
1. The android app shall be connected to the online broker.
1. The car shall be connected to the online broker
1. Upon connection establishment, the broker shall transfer data between the car and the android app
1. Upon the app connection establishment with the broker, a popup messgae should appear
1. Upon the app disconnection to the broker, a popup messgae should appear
1. The smart car shall respond to the commands/data it receives via the MQTT connection.
1. The app shall display the feed captured by the car camera sensor
## Non-Functional Requirements:
1. The time to connect the smart car with the android app shall not exceed 50 seconds.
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


