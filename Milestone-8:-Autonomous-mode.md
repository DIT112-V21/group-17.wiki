### Description

The car should drive autonomously and avoid obstacles when the mailman choses the autonomous driving mode


**Functional Requirements**

1. Upon request, the car shall move forward autonomously
1. The car shall stop every 5 seconds
1. The car shall rotate when facing an obstacle and turn left
1. The app shall disable manual control

**Non-Functional Requirements**
 
1. When in autonomous driving mode, the app shall not allow the mailman to control the car the car manually 
1. The car shall be able to avoid 100% of the obstacles.

## Assumptions
1. The car and app are connected to the broker
1. The emulator displays the car
1. The mailman is logged in

## Scenario
1. The mailman logs in
1. The mailman clicks on manual control
1. The mailman clicks on autonomous mode
1. The car drives autonomouly
1. The mailman stops the car throgh stop button
1. The mailman logs out
