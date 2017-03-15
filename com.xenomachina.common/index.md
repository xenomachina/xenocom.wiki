[com.xenomachina.common](.)

## Package com.xenomachina.common

### Types

| Name | Summary |
|---|---|
| [Holder](-holder/index.md) | `data class Holder<T>`<br>A `Holder<T>?` can be used where one needs to be able to distinguish between
having a T or not having a T, even when T is a nullable type. |

### Functions

| Name | Summary |
|---|---|
| [orElse](or-else.md) | `fun <T> `[`Holder`](-holder/index.md)`<T>?.orElse(fallback: () -> T): T`<br>Dereferences the [Holder](-holder/index.md) if non-null, otherwise returns the result of calling [fallback](or-else.md#com.xenomachina.common$orElse(com.xenomachina.common.Holder((com.xenomachina.common.orElse.T)), kotlin.Function0((com.xenomachina.common.orElse.T)))/fallback). |
