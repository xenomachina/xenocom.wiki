[com.xenomachina.common](../index.md) / [Holder](.)

# Holder

`data class Holder<T>` [(source)](https://github.com/xenomachina/xenocom/blob/master/src/main/kotlin/Common.kt#L27)

A `Holder<T>?` can be used where one needs to be able to distinguish between
having a T or not having a T, even when T is a nullable type.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `Holder(value: T)`<br>A `Holder<T>?` can be used where one needs to be able to distinguish between
having a T or not having a T, even when T is a nullable type. |

### Properties

| Name | Summary |
|---|---|
| [value](value.md) | `val value: T`<br>the value being held |

### Extension Functions

| Name | Summary |
|---|---|
| [orElse](../or-else.md) | `fun <T> Holder<T>?.orElse(fallback: () -> T): T`<br>Dereferences the Holder if non-null, otherwise returns the result of calling [fallback](../or-else.md#com.xenomachina.common$orElse(com.xenomachina.common.Holder((com.xenomachina.common.orElse.T)), kotlin.Function0((com.xenomachina.common.orElse.T)))/fallback). |
