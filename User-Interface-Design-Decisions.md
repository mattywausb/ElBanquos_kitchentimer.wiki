When creating the kitchen timer there have been a lot of options how to represent the time, states and how to interact.

This article describes the main decisions and gives insights about the reasons.

#Overall restrictions
The number of Elements to read and interact should be as less as possible to fullfill the followin requirements.
* State and progress of all timers must be visible at a glance
* Purpose of dedicated buttons should never change
* Interactiontypes must be restricted to push/release/push long/release after long push
    * No interaction with multiple buttons at the same
    * No "dance" or complex combination interaction   

From this restriction the design with
* one dedicated button and LED for every timer
* 8 seven segment LED Displays (devidable into 4 groups=one for every timer)
* one general encoder+button 
seems to be the cheapest option. (There are more options, see Article "Interface Variations"

#Designing the main workflow
The main workflow for a timer is: 
* select a time
* start the timer
* hear the alarm
* stop the alarm
When designing this for a multi timer clock, the first step has three flavours:
* select time before the timer
* select the timer before deciding the time
* (and the combination) selet time, select timer, adjust time before start

All methods should be supported and easy to handle.

#Button Assignment
With one button, dedidacted to every timer an one general encoder, there are 5 possible operations available for every timer.
* Timer-button push , long push
* general encoder movement
* general encoder push, long push
When starting the protoype development, it was very fast clear, that the timer-button always has the intituive character of "acknowledgement". Since also pushing the encoder is a general form of acknowledgement.
(to be continued...)
