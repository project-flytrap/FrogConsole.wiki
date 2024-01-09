### Creating Custom Commands

To create a custom command, first go to DevConsoleHandler.gd.

Add your custom command to the custom_functions dictionary, with the key being the name of your command (You will use this to call the command), and the value being a description of your command.

![AddingCustomCommandNames](https://github.com/project-flytrap/FrogConsole/assets/77651264/7f2c1452-ce84-4a70-b2f0-017b5af00cfa)

Next, create a function with the same name of your command. This must be equal to the key from earlier, and give it two parameters like so:

`func example_command(string_array : PackedStringArray, _parsed_string : String):`


***

Let's break down what each of the parameters are:

* **string_array** - This is the parsed line that called the command from the dev console, split by whitespace as an array of strings.
* **parsed_string** - This is the parsed line that called the command from the dev console, split by whitespace as a string.

**Example:**

![image](https://github.com/project-flytrap/FrogConsole/assets/77651264/35034191-341f-461f-8004-437917540f8d)

It will call the function example_change_gravity with string_array = ["example_change_gravity", "15"], and parsed_string = "example_change_gravity 15"
