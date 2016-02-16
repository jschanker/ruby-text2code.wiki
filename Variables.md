<h1>Variables</h1>

Variables can be set to numbers, strings, and Booleans.  For example, consider the following Blockly code:

![variables-set](https://cloud.githubusercontent.com/assets/9159008/12046320/09533030-ae85-11e5-806f-74f3d8ae2ba5.png)

This can be accomplished with the following instructions:

    set generic_number_variable to 3.14
    set generic_string_variable to "Ruby and Text2Code!"
    set generic_boolean_variable to true

These variables can then be used in expressions.  Here are some examples:

    puts (2 * generic_number_variable).to_s + " is the approximate circumference of the unit circle."
    puts (from text generic_string_variable get substring from letter 1, (length of generic_string_variable)-1) + " make a great combination!"
    if generic_boolean_variable then
        puts "Yes, I really am true!"
    end

Note that parentheses are needed sometimes to make the code be interpreted correctly.