Validator/fixer addMissingField041.js

If record has no field 041, but 008/35-37 contains a proper language code, derive field from 008/35-37.
Example: if 008/35-37 is 'foo', the fixer typically creates following field:

041 ## $a foo

However, for music the subfield code is different:

041 ## $d foo