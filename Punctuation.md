# Summary
**TODO**
# Rules
Field end in punctuation. There is a period unless last actual (**?**) subfield ends with a punctuation mark.
## Punctuation characters
The following characters are considered as punctuation marks:
- An ending mark of punctuation is a period: `.`
- A closing parenthesis: `)`# 
- A closing bracket: `]`
- A quotation mark: `"`
- A question mark: `?`
- An exclamation mark: `!`
- A hyphen (Usually used at the end of an open date): `-`
## Subfield types
- Name portion: **NAME**
- Name portion control subfield: **NAME_CONTROL**
- Title portion: **TITLE**
- Name and title portions: **NAME_AND_TITLE**
- Subject division portion: **SUBJECT_DIVISION**
- Field control subfield: **FIELD_CONTROL**
## Control subfields
Control subfields (Both name portion control subfields and field control subfields) are outside punctuation; They do not get punctuation themselves and field/portion end and/or preceding subfield punctuation caused by a following  subfield is added to the next preceding actual subfield.
### Exceptions
- If last subfield of field (**or name portion?**) is $j, no field ending/portion ending punctuation is added
## Other subfields
Subject subdivision portion, name portion and title portion are separated by punctuation. A period is added in the last actual subfield of a portion, unless it already ends in mark of punctuation. 
### Exceptions
- When using finnish thesauri, subject subdivision does not end in punctuation?
- If name portion data ends with quotations mark, punctuation (period) is placed inside it.
- If name portion is followed by subject subdivision portion, it does not end in added punctuation
## Subfield rules
Subfields have rules for punctuation preceding the subfield. Different subfields have different punctuation rules:
- No preceding punctuation: **NONE**
- Preceding period, unless preceding subfield has ending period in data?: **PERIOD**
- Preceding comma, unless subfield begins with a bracket: **COMMA**
- Preceding comma, unless preceding subfield ends in a hyphen (question mark, exclamation mark, a parenthesis  or bracket?): **COND_COMMA**
- Preceding semicolon: **SEMICOLON**
- Preceding colon: **COLON**
