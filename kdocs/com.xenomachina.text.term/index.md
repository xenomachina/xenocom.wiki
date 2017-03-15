[com.xenomachina.text.term](.)

## Package com.xenomachina.text.term

### Extensions for External Classes

| Name | Summary |
|---|---|
| [kotlin.String](kotlin.-string/index.md) |  |

### Functions

| Name | Summary |
|---|---|
| [codePointWidth](code-point-width.md) | `fun codePointWidth(ucs: Int): Int`<br>Returns an estimated cell width of a Unicode code point when displayed on a monospace terminal.
Possible return values are -1, 0, 1 or 2. Control characters (other than null) and Del return -1. |
| [columnize](columnize.md) | `fun columnize(vararg s: String, minWidths: IntArray? = null): String` |
