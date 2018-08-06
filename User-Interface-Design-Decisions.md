When creating the kitchen timer there have been a lot of options how to represent the time, states and how to interact.

This article describes the main decisions and gives insights about the reasons.

# Overall restrictions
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

# Designing the main workflow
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

# Button Assignment
With one button, dedidacted to every timer and one general encoder, there are 5 possible operations available for every timer.
* Timer-button push , long push
* general encoder movement
* general encoder push, long push
Using the timer button to select a timer for setting, checking and alarm acknowledge is very straight foreward.

During protoype testing, it was clear very early, that when changing the timesetting of a timer, both, the timer-button and the general encoder button, have the intuitive character of "acknowledgement".  

At second glance, the character of the buttons varies according to the state of the current operation:
* timer-button just got pushed to start an operation
    * immidate next push of timer-button has a "cancel" character
    * immediate next push of encoder has general meaning 
* after starting an operation and changed the time value 
    * immediate next push of timer-button or encoder button has "acknowledge" character

After this was claryfied, there were not many options left to give other operations an easy handling. This is, what seemed most intutitive:
* deactivate a timer: timer-button very long push, when timer is "in set mode": [Full procedure: "push"+"very long push"]. Since deactivation is nothing you want to do by accident, this is a reasonable complexitiy
* pause / unpause timer: select-button push, when timer is active and  in "set mode" wihtout any previous modification of the time value [Full procedure: "timer button push"+"Select button push"]
* cancel current timer entry: long select button push, after timer setting was changed by encoder turn
* show start time of current timer: long select button push when timer is active and  in "set mode" wihtout any previous modification of the time value 
