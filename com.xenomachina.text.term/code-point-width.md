[com.xenomachina.text.term](index.md) / [codePointWidth](.)

# codePointWidth

`fun codePointWidth(ucs: Int): Int` [(source)](https://github.com/xenomachina/xenocom/blob/master/src/main/kotlin/TextTerm.kt#L108)

Returns an estimated cell width of a Unicode code point when displayed on a monospace terminal.
Possible return values are -1, 0, 1 or 2. Control characters (other than null) and Del return -1.

This function is based on the public domain [wcwidth.c](https://www.cl.cam.ac.uk/~mgk25/ucs/wcwidth.c)
written by Markus Kuhn.

