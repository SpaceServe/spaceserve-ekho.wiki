To create a Minecraft Text object, [`ekho() { }`](#the-ekho-method) is used. This method is the base of any Text object generated with Ekho.

## Ekho Structure
[`ekho() { }`](#the-ekho-method) has 2 optional parameters: the base string, passed into the parentheses, and a lambda. The base string is 
what the *root* of the generated Text object will be. By default, any style applied to the root is inherited by all following components. It 
is the equivalent of 'root' in `LiteralText("root").append(LiteralText("component"))`. The lambda is used to define the style of the ekho, 
and the components that are appended to the root. To add components, simply invoke a string inside the lambda.

Example:
```kt
// Using Text:
LiteralText("root")
    .append(
        LiteralText("component1")
            .append(LiteralText("component2")
    )
)

// Using Ekho:
ekho("root") {
    "component1"()
    "component2"()
}
```


## The `ekho` Method
*Below is the code for the method found in [Ekho.kt](https://github.com/SpaceClouds42/Ekho/blob/c01e486f0b2586193e914d56074f37efea94502b/src/main/kotlin/us/spaceclouds42/ekho/Ekho.kt#L164)*
```kt
/**
 * Create a [Text] object using [EkhoBuilder]
 *
 * @param base the first part of the text, optional, defaults to empty string
 * @return a [Text] object
 */
fun ekho(base: String = "", method: EkhoBuilder.() -> Unit = { }): Text {
    return EkhoBuilder(LiteralText(base), method).create()
}
```