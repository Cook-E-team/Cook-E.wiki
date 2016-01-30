Code in the Cook-E project should follow the [Android code style rules](https://source.android.com/source/code-style.html),
with the following exceptions:

* Names of fields may start with any letter
* For positioning of curly braces, [Stroustrup style](https://en.wikipedia.org/wiki/Indent_style#Variant:_Stroustrup)
is acceptable. This means that an `else` keyword may appear on the line after
the closing curly brace that precedes it.


        // OK (Stroustrup style)
        if (...) {
            ...
        }
        else {
            ...
        }

        // OK (Java style)
        if (...) {
            ...
        } else {
            ...
        }
