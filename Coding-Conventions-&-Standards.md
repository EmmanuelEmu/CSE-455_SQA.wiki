# Coding Conventions & Standards
Coding standards are a set of guidelines and best practices that are used to create consistent, 
high-quality code. They help to ensure that code is readable, maintainable, and efficient. Coding 
standards can also help to prevent bugs and security vulnerabilities.

# Benefits of Coding Standards
1. **Improved code readability:** Coding standards can make code easier to read and understand, which can save time and effort when debugging and maintaining code.
2. **Increased maintainability**: Code that is written in a consistent and well-documented way is easier to maintain and extend.
3. **Reduced errors:** Coding standards can help to prevent common coding errors, which can improve the quality and reliability of code.
4. **Enhanced collaboration:** Coding standards can help to facilitate collaboration among developers by ensuring that everyone is following the same guidelines.

# Coding Style
1.  Specify the coding style to be followed (e.g., indentation, naming conventions).
2.  Define rules for spacing, line length, and code organization.

## Indentation
### Use 4 space per Indentation level
    ### Good
       def example_function():
         if x > 0:
           print("x is positive")
    ### Bad - using tabs or different number of spaces
        def example_function():
        ↦if x > 0:
        ↦ ↦ print("x is positive")

### Naming convention
 1. **Variables:**
    • Use descriptive names. Don't use single letters unless it's a loop variable.
    • Use lowercase with underscores for readability (snake_case).
    ### Good
        user_age = 25
    ### Bad - not descriptive
        u = 25
 2. **Constants:**
    Use all uppercase with underscores for constants.
    ### Good
       PI = 3.14
    ### Bad - not using uppercase
       pi = 3.14
 3. **Functions:**
    Use lower case with underscore
    ### Good
        def calculate_area(radius):
          return 3.14 * radius ** 2
    ### Bad - not using lowercase or underscores
        def calculateArea(radius):
          return 3.14 * radius ** 2
 4. **Classes:**
    Use CamelCase for class name
    ### Good
        class MyClass:
          pass
    ### Bad - not using CamelCase
        class my_class:
          pass
 5. **Modules/Scripts:**
    ### Good
        import my_module
    ### Bad - not using lowercase or underscores
        import myModule
 6. **Packages:**
    User lowercase with no underscore
    ### Good
        from mypackage import module
    ### Bad - using underscores
        from my_package import module

# Comments and documentation
### **Comments:**
Comments are used for explaining parts of the code and are not executed by the Python 
interpreter. They help programmers understand the logic behind the code.

**1. Single-line comments:**
### This is a single-line comment
    variable = 10 /// Another comment for clarity
**2. Multi-line comments:**
###   
    """
    This is a multi-line comment.
    It can span multiple lines for more extensive 
    explanations.
    """
    variable = 10