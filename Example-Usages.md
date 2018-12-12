# Simple Data Class Validation
Raw Data Class:
```kotlin
@KData
data class SimpleRawData(
    @KData.Field(allowNull = true)
    val status: Boolean?,
    @KData.Field
    val first_name: String?,
    @KData.Field
    val last_name: String?,
    val last_update: String
)
```
Example usage:
```kotlin
val simpleRawData = SimpleRawData(
    status = null,
    first_name = "Jane",
    last_name = "Doe",
    last_update = "01-01-2001 : 00:00"
)
println(simpleRawData.validate())
```
Output:
```sh
$ SimpleRawDataValidated(statusValidated=null, first_nameValidated=Jane, last_nameValidated=Doe)
```

***

# Nested Data Class Validation
Raw Data Class:
```kotlin
@KData
data class NestedRawData(
    @KData.ParentField
    val account: Account?,
    val last_update: String?
)
data class Account(
    @KData.Field(allowNull =  true)
    val status: Boolean?,
    @KData.Field
    val first_name: String?,
    @KData.Field
    val last_name: String?
)
```
Example usage:
```kotlin
val nestedRawData = NestedRawData(
    account = Account(
        status = null,
        first_name = "Jane",
        last_name = "Doe"
    ),
    last_update = "01-01-2001 : 00:00"
)
println(nestedRawData.validate())
```
Output:
```sh
$ NestedRawDataValidated(statusValidated=null, first_nameValidated=Jane, last_nameValidated=Doe)
```