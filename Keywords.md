# What are they?
The keywords in Ekho are words that you simply type into the lambda without having to invoke them as methods, or anything else fancy like 
that. This is because the code for each keyword runs on that variable's `get()` method. To see what I am talking about, the `newLine` keyword 
is defined 
[here](https://github.com/SpaceClouds42/Ekho/blob/c2feb19e98346d8c4ca00d884a7b7c2cc8944d19/src/main/kotlin/us/spaceclouds42/ekho/Ekho.kt#L14).

## Style
Aside from the `newLine` keyword, all of them are used for styling, in [`style() { }`](https://github.com/SpaceClouds42/Ekho/wiki/Style#the-style-method). The color keywords are the 14 Minecraft colors, and the other style words are for general formatting.

### Colors
* black
* darkBlue
* darkGreen
* darkAqua
* darkRed
* darkPurple
* gold
* gray
* darkGray
* darkBlue
* green
* aqua
* red
* lightPurple
* yellow
* white

### Formatting
* bold
* noBold
* italics
* noItalics
* underline
* noUnderline
* strikethrough
* noStrikethrough
* obfuscated
* noObfuscation

The negated formats are used for overriding an inherited style. An example use case is below.
```kt
ekho {
    style {
        green
        bold
        underline
    }
    "green, bold, and underlined text"()
    "green, underlined, and not bold text" {  // The green color style is inherited
        style {                               // along with the bold and underline 
            noBold                            // formats. To remove just the bold, 
        }                                     // noBold is used.
    }
}
```