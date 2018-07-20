# Language Agnostic Guidelines
* Document every method you write. At a bare minimum, documentation should tell a user what a method does, what all its parameters mean, and what its return value looks like. Simple getter methods can get away without explicitly documenting what the method returns.
* Document every class you write. Class documentation should give an overview of what the class does, and should try to give some hint of how the class works within the context of the entire program.
* If you use spaces to format your code, use four spaces for each indentation block. This will ensure that all the code looks uniform.
* I don't care if you use spaces or tabs. Both C++ and Java are whitespace agnostic, so this project is as well.
* Make sure your code compiles and runs properly before submitting it.
* Put spaces around binary operators (+, -, *, etc). This vastly improves code readability.
* Use descriptive variable names. This should go without saying, but I see plenty of code with one-letter variable names. If your variable name only has one letter, there better be a good reason for it.
* Prefer exceptions over error codes
* Never have an empty catch block. Never. At the bare minimum, catch blocks should log the exceptions so we know what went wrong.
 
# C++ Guidelines
* Use C++14. We're not writing C-with-classes. Take full advantage of modern C++'s language features.
* I use snake_case for naming methods, classes, variables, whatever. I'd prefer that you also use snake_case, but it's fine if you don't.
* Do not use Hungarian notation. Don't even put "m_" in front of member variable names. The only exception is putting "i" in front of interface names.
* Comments should be written in the doxygen style.
* This is not C, and this is not the 80s. Don't use C-style naming, where all the vowels and half of the consonants are absent from names. Spell things out.
* Try to avoid `using namespace X` statements. This is especially important for namespace std. Leave the type names and function names with the namespace prefix in front of them. This will avoid name collisions.
 
# Java Guidelines
* Use Java 8. Take full advantage of the features it provides.
* Java beans are the worst. Don't blindy write getters and setters for every instance variable. Only write getters and setters if they're necessary for the class to function. Blindly writing them for every instance variable is inefficient and compromises encapsulation.
* I use camelCase for method and variable names and CapitalCamelCase for class and interface names. This is pretty much the Java standard, so let's all use it as well.

# Logging
Nova has the following log levels (in both languages):
* FATAL: The application literally cannot continue past this point and the only option is to die
* ERROR: Mostly useful for validation errors in the shaderpack loader, this is when something went wrong that the user could reasonably fix, and the program can reasonably run without it
* WARN/WARNING: The user did something sub-optimal, but we can continue reasonably well from here
* INFO: Stuff of passing interest to the user or to us. INFO level logs DO NOT happen once per frame. They should be either the result of a user action or the result of something that happens every few seconds
* DEBUG: Stuff that is helpful for the user or us to figure out what they did wrong. DEBUG level logs DO NOT happen once per frame. Could be more verbose information about how Nova loads their shaderpack, more detailed info about what's on screen and how it's being rendered, etc
* TRACE: Stuff that is helpful for deep debugging. Mostly for us. TRACE level logs can happen once or more per frame and can do things like printing out the values of Vulkan handles or other useful things that are pretty low level