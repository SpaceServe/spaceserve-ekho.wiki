# What are they?
The keywords in Ekho are words that you simply type into the lambda without having to invoke them as methods, or anything else fancy like 
that. This is because the code for each keyword runs on that variable's `get()` method. To see what I am talking about, the `newLine` keyword 
is defined 
[here](https://github.com/SpaceClouds42/Ekho/blob/c2feb19e98346d8c4ca00d884a7b7c2cc8944d19/src/main/kotlin/us/spaceclouds42/ekho/Ekho.kt#L14).
