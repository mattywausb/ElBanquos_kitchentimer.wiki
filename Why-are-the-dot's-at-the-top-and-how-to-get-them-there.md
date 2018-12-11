# Dots at the top ? 
My first prototype used the normal decimal points to separate the minutes from the seconds. In the short representation that shows 1 digit for the minute and 1 digit for 10 seconds this lead to irritation. The timer counted from 2.0 to 1.5 and beeing familiar with decimal time representation I often converted 1.5 into 1:30 in my head. By putting the dot at the top of the display, the notation relates more to the typical geographical notation (e.g. 1'30). This leads to the correct association.

# How to get the dots at the top of the display ?
* turn the display module upside down
* program the characters accordinlgy (in my case I modified the library and added an option to change direction)
