<h1>Math functions</h1>

The code fragments below assume that generic_number_variable was previously set to an integer (or any decimal number where sensible) according to Variables. E.g.,

set generic_number_variable to 42

If one of these phrases doesn't seem to work in a larger expression or statement, try surrounding the entire code phrase with parentheses.

<h2>Remainder</h2>

![number-functions-remainder](https://cloud.githubusercontent.com/assets/9159008/12046796/04b8798c-ae8e-11e5-9782-abb398dedcda.png)

    remainder of generic_number_variable divided by 10

<ul>
<li>10 can be replaced with a variable storing an integer.</li>
<!--<li>To use a numeric literal or generic_number_variable set in the usual Ruby way, change the space preceding divided to a . as follows:
    remainder of 42.divided by 10-->
</ul>

<h2>Numeric properties/divisibility</h2>

![number-relations-even-odd-prime-whole-positive-negative-divisible-by](https://cloud.githubusercontent.com/assets/9159008/12046866/71e3e87e-ae8f-11e5-83f2-3d6d8821804a.png)

    generic_number_variable is even
    generic_number_variable is odd
    generic_number_variable is prime
    generic_number_variable is whole
    generic_number_variable is positive
    generic_number_variable is negative
    generic_number_variable is divisible by 10

<h2>Square root and absolute value</h2>

![number-sqrt-abs](https://cloud.githubusercontent.com/assets/9159008/12046960/248fb92a-ae91-11e5-9eda-72db1dc5e477.png)

    square root generic_number_variable
    absolute generic_number_variable

<ul>
  <li>sqrt generic_number_variable also works.</li>
  <li>generic_number_variable can be replaced with any numeric literal or even if generic_number_variable were set in the usual Ruby way via the assignment operator.</li>
</ul>

<h2>Changing number stored by variable</h2>

![number-change](https://cloud.githubusercontent.com/assets/9159008/12046997/d37a4856-ae91-11e5-8977-e802e5a75bc3.png)

This can be accomplished via the following:

    increase generic_number_variable by 10

Other options include e.g.,

    decrease generic_number_variable by some_other_number_variable
    multiply generic_number_variable by 10
    divide generic_number_variable by some_other_number_variable