Errors returned with 422 status as:

{

   "field1" : [ERR1, ERR2, ...],

   "field2" : [ERR]

}

field1, field2 - names of fields of objects passed to server in body of POST request

Possible values for errors:

"EMPTY_FIELD" - value should be not null

"TOO_SHORT" - small length

"TOO_LONG" - too long

"INVALID" - not valid

"ALREADY_TAKEN" - value already exists

"LIMIT_REACHED" - maximum limit reached

"NOT_MACHED" - sent values not matched (passwords, etc)