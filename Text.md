<h1>Text</h1>

The code fragments below assume that <em>string_variable</em> was previously set according to [[Variables|variables]].  E.g.,

    set string_variable to "abcdefgdef"

If one of these phrases doesn't seem to work in a larger expression or statement, try surrounding the entire code phrase with parentheses.

<h2>Length of string</h2>

![string-functions-length](https://cloud.githubusercontent.com/assets/9159008/12044144/aec30e8a-ae5a-11e5-8cc4-1fe72d253b17.png) 

    length of string_variable

This works even if string_variable is replaced with a string literal such as "abcdefgdef" or a string variable set in the usual Ruby way (e.g., string_variable = "abcdefgdef")

<h2>Find position of first/last occurrence of substring</h2>

![string-functions-find-first](https://cloud.githubusercontent.com/assets/9159008/12044245/4784bd0c-ae5c-11e5-9190-e13f9f9d8971.png)

    from text string_variable find first occurrence of text "abc"

<ul>
<li>Replacing first with last gives you the last occurrence of the text.</li>
<li>If the string isn't found, the expression returns nil instead of a number as is the case with Ruby's index/rindex String methods.</li>
<li>Indices go from 1 to the length of string_variable (instead of 0 to length-1) so the above would result in 1 instead of 0.</li>
<li>"abc" can be replaced with a string variable, say substring_variable, that was set using the usual substring_variable = "abc" or Set substring_variable to "abc" statements.</li>
<li>string_variable can be replaced with a string literal provided that find is preceded by a . instead of a space as follows:</li>
</ul>
    from text "abcdefgdef".find first occurrence of text "abc"

<h2>Get letter at position in string</h2>

![string-functions-get-letter](https://cloud.githubusercontent.com/assets/9159008/12044391/58886796-ae5e-11e5-85b0-7763a79ca062.png)

    from text string_variable get letter 1

<ul>
<li>Indices go from 1 to the length of string_variable (instead of 0 to length-1) so the above would result in a instead of b.</li>
<li>1 can be replaced with a variable storing an integer.
<li>To use a string literal or string_variable set in the usual Ruby way, change the space preceding get to a . as follows:
</ul>

    from text "abcdefgdef".get letter 1

<h2>Get substring of string</h2>

![string-functions-substring](https://cloud.githubusercontent.com/assets/9159008/12044417/c366524e-ae5e-11e5-9a78-4e8785753a4e.png)

    from text str get substring from letter start, end

<ul>
<li>Indices go from 1 to the length of string_variable (instead of 0 to length-1).</li>
<li>start and end can be any variables storing integers and can be replaced with integer literals.
<li>To use a string literal or string_variable set in the usual Ruby way, change the space preceding get to a . as follows:
</ul>

    from text "abcdefgdef".get substring from letter start, end

<h2>Input</h2>

![string-functions-prompt-for-text](https://cloud.githubusercontent.com/assets/9159008/12044435/35685c84-ae5f-11e5-9abe-b11799f4c6a7.png)

    prompt to get text with message "Enter something interesting:"

text can be replaced with number to attempt to convert the entered expression into a decimal number.  The function is implemented by returning gets.chomp or the result of applying .to_f in the case that text is replaced with number.