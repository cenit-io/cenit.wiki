Allow that objects flow through the hub

* Events trigger flow
* Default event 'created' and 'updated'
* Custom Event
* Connect objects to flows

## Custom Event

Using the approach of RailsAdmin for filter 

### Number [Decimal, Float, Integer]
* number: especific_number
* Between: start: [- infinite] end: [+infinite]
* is_present? (insure that is present)
* is_blanck? (nil or zero)

### Date
* Between … and …
* Today
* Yesterday
* This [Week, Month, Trimestral, Semestre, Year] 
* Last [Week, Month, Trimestral, Semestre, Year]
* is_present? (insure that is present)
* is_black? (nil or zero)

###String 
* Is exactly
* contain
* Start with: (prefix)
* End with: (suffix)
* is_present? (insure that is present)
* is_black? (nil or zero)

### Boolean
* select [true, false]