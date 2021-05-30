# Use case diagram: Smart DeliRover

## Description
This diagram show an overview of how the **Smart DeliRover** system works. This Diagram has been used because it's easier to read, simple to understand, less technical and more high level.
## Smart DeliRover use case diagram

<p align="center">
  <img width="850" height="650" src="https://user-images.githubusercontent.com/17044104/120105510-7db20180-c159-11eb-8fe2-0d64a368b2ff.png">
</p>

## Actors:
The system has three actors that are:
> * 🦸‍♂️Mailman
> * 🤴Receiver
> * 🚚Smart DeliRover car

## Use cases
* ### 🦸‍♂️Mailman use cases:
  * **Login:** The mailman logs in
  * **Logout:** In order to logout, the mailman should be logged in
  * **View the list of receivers:** In order to view the list of receivers, the mailman should be logged in
  * **Notify receivers to expect a delivery:** In order to notify receivers to expect a delivery, the mailman should be logged in
  * **Check the list of messages messages:** In order to check the list of messages, the mailman should be logged in
  * **Read message:** In order to Check the list of messages messages, the mailman should check the list of messages
  * **Send Pick-up message:** In order to send Pick-up message, the mailman should check the list of messages
  * **Control the DeliRover car**: In order to control the DeliRover car, the mailman should be logged in and connected to the broker
* ### 🤴Receiver use cases
  * **Check list of messages:** In order to check the list of messages, the receiver should be logged in
  * **Read message:** In order to Check the list of messages messages, the receiver should check the list of messages
  * **Confirm availability:** In order to confirm availability, the receiver should check the list of messages and receive Expect delivery message
  * **Confirm Pick-up:** In oder to confirm, the delivery pick-up the receiver should check the list of messages and receive pick-up delivery message and confirmed availability
  * **Logout:** In order In order to logout, the receiver should be logged in
* ### 🚚DeliRover car use case:
  * **Move:** In order for the car to move, the mailman should control the car and the car should be connected to the broker




