[incomplete]

*Under construction, come back soon* 🔨


## The `style` Method
*Below is the code for the method found in [Ekho.kt](https://github.com/SpaceClouds42/Ekho/blob/c01e486f0b2586193e914d56074f37efea94502b/src/main/kotlin/us/spaceclouds42/ekho/Ekho.kt#L43)*
```kt
fun style(method: StyleBuilder.() -> Unit) {
    root.style = StyleBuilder(root.style.let { if (inherit) { it } else { Style.EMPTY } }).apply(method).create()
}
```