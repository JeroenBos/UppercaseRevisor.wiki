Specs Uppercase Reviser 


When the program is invoked, it may perform either of two actions. Both require that shift was pressed and released recently (within the last buffer_size keystrokes). If no key was pressed between the pressing and releasing of the shift and a key was pressed within margin milliseconds after releasing the shift key, that character is capitalized. If no such key was pressed, but a key is within the margin before the shift key was pressed, that key is capitalized. 
If the character after the shift release was capitalized, but the program is invoked consecutively, undo this and capitalize the character before the shifts
Secondly, if two or more characters were inserted between pressing and releasing the shift key, the last character is decapitalized (the opposite of ‘to capitalize’). A consecutive invocation of this program also decapitalizes the character before that, etc. 
When all consecutive invocations of this program have proceeded, we could recapitalized all decapitalized ones and capitalize those after the recapitalized string (up to index). 
If a single character was inserted between pressing and releasing the shift key, invocation of this program is like toggle which character(s) should have been capitalized. The order of these is contingent, but we could toggle between

1) if within margin after releasing the shift key, capitalize the first character after releasing the shift key
2) if with margin before pressing the shift key, capitalize the last character before pressing the shift key
3) decapitalize the single character 

Capitalization is the replacement of a lower case character by the corresponding upper case one. Furthermore, non-alphabetical characters are replaced by their ‘shifted counterpart’ on their key, i.e. 
9→(
;→ ∶
.→ >
et cetera. 
Replacement is simulating enough backspace presses and simulating the keys in order to result in the net replacement of a character by its (generalized) upper or lower case counterpart. 

