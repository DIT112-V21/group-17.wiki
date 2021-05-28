## Description
The communication between the mailman and the receivers should be establishe through sending and receiving standard messages, the user can only click on a button instead of writing the message to optimise time


## Functional requirements 
1. Upon request, the mailman app version shall send expect delivery message to the receiver
1. After clicking on Expect, a popup message should appear mentioning the name of the receiver
1. Upon request, the receiver shall be able to view the list of messages received
1. Upon request, the receiver shall inform the mailman of his availability to receive the delivery
1. Upon request, the receiver shall inform the mailman of not being able to receive the delivery
1. Upon request, the receiver shall view the detail of the message sent to expect a delivery
1. The receiver shall choose only either available or not available
1. If the receiver clicks on _**Available**_ a message shall be sent to the mailman
1. If the receiver clicks on _**Not vailable**_ a message shall be sent to the mailman
1. Upon clicking on Not available, a popup message should appear mentioning the name of the mailman
1. Upon clicking on Available, a popup message should appear mentioning the name of the mailman
1. The mailman shall be able to view the messages received
1. Upon request, the mailman app version shall send pick up delivery message to the receiver
1. Upon clicking on _**Pick up**_, a popup message should appear confirming message sent and mentioning the name of the receiver
1. A message shall be sent upon clicking on _**Pick Up**_ to the receiver
1. A confirmation button shall appear to the receiver if the message received is "Pick up"
1. If the title of the message is Expect, Available and Not available buttons shall appear to the receiver
1. If the title of the message is Avalable, "pick up" button shall appear to the mailman
1. Upon clicking on _**Confirm**_ a message shall be sent to the mailman
1. Upon clicking on _**Confirm**_, a popup message should appear mentioning the name of the mailman
1. Upon clicking on _**Confirm**_, the button shall be disabled
1. upon clicking on the message title, a message dialog shall appear
1. The message dialog shall display the message sender's name
1. The message dialog shall display the message content
1. The message dialog shall display the time the message was received 

## Assumptions
1. The mailman is logged in
1. The receiver is logged in

## Scenario

> 1. The mailman clicks on Notify receivers
> 1. The mailman choses the receivers and click on Expect button corresponding each receiver
> 1. The receiver receives a message to expect a delivery
> 1. The receiver click on available
> 1. The mailman checks his list of messages
> 1. The mailman click on pick up
> 1. The receiver checks the list of messages
> 1. The receiver clicks on confirm
> 1. The mailman checks the messages
> 1. The mailman view the people who confirmed
> 1. The mailman delivers mails using the car ! Vroom Vromm!!

