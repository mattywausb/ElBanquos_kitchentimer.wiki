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

seem to be the cheapest option. (There are more options, see Article "Interface Variations")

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

# Button "Vocablulary"
With one button, dedidacted to every timer and one general encoder, there are 5 possible operations available for every timer.
* Timer-button push , long push
* general encoder movement
* general encoder push, long push

Using the timer button to select a timer for setting, checking and alarm acknowledge is very straight foreward.

During protoype testing, it was clear very early, both, the timer-button and the general encoder button, have the main charakter of "acknowledgement" or "forewarding/modifying in the workflow". So using a simple push of any of these butting for "cancel" signals was no option. 

At second glance, the intutive assumption about the character of the buttons varies according to the state of the current operation:
* timer-button just got pushed to start an operation
    * immidate next push of timer-button has a "cancel" character
    * immediate next push of encoder has general meaning 
* Encoder was turned to change a time value 
    * immediate next push of timer-button or encoder button has "acknowledge" character

So the main button vocabulary in the concept is:
* push for both buttons "start/select/modify/enter" 
* push for timer buttons: "revert just started, switch selection"
* long for both buttons: : cancel / deactivate  
* long push for encoder button: alternate display

The following list is the final solution:
* timer-button short push:
    * when timer is on _alert_: **acknowledge** alert
    * when _no_ timer is selected:
         * when _no time selection_ is in process: 
             * when timer is not deactivated: **select timer** for showing long time / setting
             * when timer is deactivated: **begin time selection** for the timer using the preset time of the timer
         * when a _time selection_ is in process:
             * when timer is not running: **start** timer with the time
             * when timer is aleady running: show error information and fall back to selected time
    * when timer is already selected:
         * when time was _not changed_: **fall back** to main display
         * when time was _modfied_ by user: **Start timer** at the selected time, fall back to main display
    * when other timer was selected:
         * when time was _not changed_: **select timer** for showing long time 
         * when time was _changed_:
             * when timer is not running: **select timer** with selected time 
             * when timer is running:  show error information and fall back to selected time and previous timer in set mode

* timer-button long push(very long):
    * when timer was already selected: **deactivate** the timer [Full deactivation procedure: "push timer button "+"very long push of same timer-button"]. This method should prevent accidential deactivation good enough

* encoder-button push:
    * when _no_ timer is selected: **Nothing**
    * when timer is selected:
         * when time is _not changed_ : **toggle hold/no hold**
         * when time has been _changed_: **Start timer** at the selected time, fall back to main display

* encoder-button long push:
    * when _no_ timer is selected: **Nothing**
    * when timer is selected:
         * when time is _not changed_ : **Show **start time of timer
         * when time has been _changed_: **Discard** changes and fall back to main display

* encoder-turning:
    * when no timer is selected: Start "free time selection" using a default value
    * when timer is selected: modify time value 

# Is there a copyright to this design ?

No !

All  insights and decisions leading to the upper concept come from observation of (my own) human behaviour. It is not a big  invention or expensive creative process but the result of some logical conclusions. I believe, that interfaces should never be restrictable in their application. Interfaces are like languages. They should be free, so they can be spread and used by everybody who needs them. 

