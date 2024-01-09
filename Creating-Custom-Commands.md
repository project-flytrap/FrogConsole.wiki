### Creating Custom Commands

To create a custom command, first go to DevConsoleHandler.gd.

Add your custom command to the custom_functions dictionary, with the key being the name of your command (You will use this to call the command), and the value being a description of your command.

![AddingCustomCommandNames](https://github.com/project-flytrap/FrogConsole/assets/77651264/7f2c1452-ce84-4a70-b2f0-017b5af00cfa)

Next, create a function with the same name of your command. This must be equal to the key from earlier, and give it two parameters like so:

`func example_command(_string_array : PackedStringArray, _parsed_string : String):`


***

Let's break down what each of the parameters are:

* **string_array** - This is the parsed line that called the command from the dev console, split by whitespace as an array of strings.
* **parsed_string** - This is the parsed line that called the command from the dev console, split by whitespace as a string.

**Example:**

![image](https://github.com/project-flytrap/FrogConsole/assets/77651264/35034191-341f-461f-8004-437917540f8d)

It will call the function example_change_gravity with string_array = ["example_change_gravity", "15"], and parsed_string = "example_change_gravity 15"
* It is worth noting that the string_array[0] will ALWAYS be the function name. This means that your first argument will be string_array[1]. 
* The elements of this array are also ALWAYS strings! This means you will need to typecast arguments for things like numbers. I've included some functions to help with this, which I'll explain below.

From here, you can now implement your own functionality using these parameters. To help you, I've included some functions to expedite the process.

### Helpful functions
* `convert_string_to_var(text : String)` Returns the typecasted input as a variant. If it can't find a matching variant type, it will return the original string. For instance, `convert_string_to_var("15")` returns the integer 15.
* `check_type_error(input, valid_types : Array)` Returns true if and only if the input's type is in the array of valid_types. Use the enumerated types, like TYPE_FLOAT. For instance, `check_type_error(15, [TYPE_INT, TYPE_STRING])` returns true because 15 is of TYPE_INT.
* `enforce_minimum_size(string_array : PackedStringArray, min_size : int)` Returns true when string_array's size is at least min_size. Use this to test if you have enough arguments to call a command, for instance, if my command has 1 argument, then the min_size should be 2 (The function name is the first entry of string_array).
* `get_console()` Returns a reference to the console.
* `print_to_console(text : String)` Prints text to console. Note you can use BBCode.
* `log_error(text : String)` Prints text to console in red.
* `str_to_bool(text : String)` Returns true if and only if text is 1 or text is true
* `bool_to_enabled_disabled(b : bool)` Returns the string enabled if b is true, and disabled if b is false

### Example function walkthrough

***

To help get you started, I've created an example custom function called `example_change_gravity`. It will accept 1 argument, which is the gravity to change to.

1. First, add our command to the custom_function dictionary, with the key example_change_gravity and value being a description of what it does.

![AddingCustomCommandNames](https://github.com/project-flytrap/FrogConsole/assets/77651264/7f2c1452-ce84-4a70-b2f0-017b5af00cfa)

2. Next, let's create the function that will be called when the command is executed. Note that it has the same name as earlier.

![image](https://github.com/project-flytrap/FrogConsole/assets/77651264/505ac4dc-4556-46dc-8c4f-a829c677df88)

3. Now, we write the function's functionality. I'll break this down in greater detail.

![image](https://github.com/project-flytrap/FrogConsole/assets/77651264/112dc033-6f28-4c45-a6a1-56853a884ec7)

1. `if !enforce_minimum_size(string_array, 2): return`
> Here, we want to check that our string_array has at least one argument. We use 2, because the first element of string_array is always the command itself. If it fails this check, the function will log the error, and we return to interrupt execution.

2. `var gravity_amount = convert_string_to_var(string_array[1])` 
> Because everything in string_array is a string, we need to typecast it to a float or int to set our gravity equal to. We access the the second entry in string_array, which is our first parameter, with `string_array[1]`, and use `convert_string_to_var()` to convert it.

3. `if !check_type_error(gravity_amount, [TYPE_INT, TYPE_FLOAT]): return`
> Now, we need to check that our gravity_amount is actually an int or a float. We do this by calling `check_type_error` with the first parameter being the variant we want to check, gravity_amount, and the second parameter being an array of enumerated types that we accept. Here, we want to make sure our gravity_amount is an int or a float, so we use the array `[TYPE_INT, TYPE_FLOAT]`. If it fails, it will log the error, and we return to interrupt execution.

4. `ProjectSettings.set_setting("physics/2d/default_gravity", gravity_amount)`
> Now that we've ensured that we have at least 1 argument, and typecasted the first argument, and verified that it is an int or float, we can change our gravity to gravity_amount!

Hopefully, this walkthrough is helpful in the implementation of your own custom commands 🐸 

