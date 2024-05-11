## Normal Time Cases - Accounted For:

* Wednesday • CLOSED
* Wednesday • OPEN 24 HOURS 
* Wednesday • OPEN 24 HRS
* Wednesday • 11:00 AM - 4:00 PM

## Edge Cases - NOT All Accounted For:

* **Duplicated Time String - Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 11:00 AM - 4:00 PM, 11:00 AM - 4:00 PM
    * Desired Logic 
        * Push Only One Instance of Time String Into Times Array
* **Gap Between Time Strings - Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 11:00 AM - 2:00 PM, 4:00 PM - 9:00 PM
        * Wednesday • 4:00 PM - 9:00 PM, 11:00 AM - 2:00 PM
    * Desired Logic
        * Push All Instances of Time Strings Into Times Array
* **Time String where Ends in 12:00 AM for Closing Time - Code Failing???; Need to Fix**
    * Actual Time String Variant(s) 
        * Wednesday • 11:00 AM - 12:00 AM
    * Desired Time String to Push to Times Array Post-Processing
        * Wednesday • 11:00 AM - 11:59 PM
* **Multiple Time Strings with Same Opening Times and One Time String with Later Closing Time - NOT Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 8:00 AM - 2:00 PM, 8:00 AM - 4:00 PM 
        * Wednesday • 8:00 AM - 4:00 PM, 8:00 AM - 2:00 PM
    * Desired Logic
        * Push Only The Instance of the Time String with the Later Closing Time Into Times Array
* **Multiple Time Strings with Same Closing Times and One Time String with Later Opening Time - NOT Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 8:00 AM - 4:00 PM, 9:00 AM - 4:00 PM
        * Wednesday • 9:00 AM - 4:00 PM, 8:00 AM - 2:00 PM
    * Desired Logic 
        * Push Only The Instance of the Time String with the Earlier Opening Time Into Times Array
* **Overlapping Time Strings - NOT Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 8:00 AM - 4:00 PM, 2:00 PM - 9:00 PM
        * Wednesday • 2:00 PM - 9:00 PM, 8:00 AM - 4:00 PM
    * Desired Time String to Push to Times Array Post-Processing
        * Wednesday • 8:00 AM - 9:00 PM
* **Time String Contained in Another - NOT Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 8:00 AM - 9:00 PM, 2:00 PM - 4:00 PM
        * Wednesday • 2:00 PM - 4:00 PM, 8:00 AM - 9:00 PM
    * Desired Time String to Push to Times Array Post-Processing
        * Wednesday • 8:00 AM - 9:00 PM
* **Combination of Multiple Edge Cases and Three or More Time Strings - NOT Accounted For**
    * Actual Time String Variant(s)
        * Wednesday • 7:00 AM - 4:00 PM, 6:00 AM - 2:00 PM, 7:00 PM - 12:00 AM
    * Desired Time Strings to Push to Times Array Post-Processing
        * Wednesday • 6:00 AM - 4:00 PM
        * Wednesday • 7:00 PM - 11:59 PM
    * Desired Logic
        * Try to Combine Logic from All Other Edge Cases; Tricky