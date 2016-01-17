## Schema
* name: _string_
* type: compute-module
* options: _sequence_

## name
The name must be unique over all compute modules.

## options
* name: _string_
* type: string | string-list | filename | filename-list | float | float-list | int | int-list 
* [ alias: _string-list_ ]
* [ default: _value-of-option-type_ ]
* [ has-argument: yes | no | optional ]
* [ help: _string_ ]
* [ required: _boolean_ ]

## Unresolved questions
* Can there be more than one type allowed?
