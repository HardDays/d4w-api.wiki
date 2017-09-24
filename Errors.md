Errors returned with 422 status as:

{

   "field1" : [ERR1, ERR2, ...],

   "field2" : [ERR]

}

Possible values for errors:

"EMPTY_FIELD" - value should be not null

"TOO_SHORT" - small length

"TOO_LONG" - too long

"INVALID" - not valid

"ALREADY_TAKEN" - value already exists

"WRONG_TIME" - wrong time

"WRONG_DATE" - wrong date

"LIMIT_REACHED" - maximum limit reached

"NOT_MACHED" - sent values not matched (passwords, etc)