Yet another punctuation besides punctuation and ending punctuation...

This validator/fixer adds functionality to both add and remove intermediate and final puntuation for many fields. This is needed by merge-reducers, as punctuation must first be stripped as part of subfield equality check. Then after merged subfields have been added, this fixer is used the second time to punctuate the modifier field.

Note that this fixer's default function only adds punctuation. However, the validator/fixer contains two exportable functions: fieldStripPunctuation(field) (for stripping) and fieldFixPunctuation(field) (strip+add).