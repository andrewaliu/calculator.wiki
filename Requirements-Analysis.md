### Motivation

The goal of this project is to "create a calculator application in JavaScript/HTML. Minimal functionality is perfectly fine, but feel free to be as creative as you like."

#### High-level requirements

1. Use the Dojo toolkit
2. Write the code as if you were coding for a commercial product (i.e. write clean, well-structured code).
3. Consider creating a unit test or two using QUnit or some similar test framework.
4. Submit the code and tests by a mutually agreed-upon date, November 12, 2013.

### Use Case

#### Description of User

Bob manages the family budget. However, he left his smartphone, tablet, and physical calculator at home.
He has only Chrome on a Windows 7 machine. He doesn't know about Windows' built-in calculator 
or MATLAB. (This is a niche market.)

#### User Goal or Purpose of Their Activity

Bob wants to figure out what his monthly income and expenses are.

### Assumptions
- The user wants to perform only arithmetic (addition, subtraction, multiplication, and division)
- The user can enter negative numbers and numbers with fractional parts
- The user understands scientific notation
- The user will never enter operands with numbers with an absolute value greater than 1e20
- The user will never require the display to show a number to more than 20 decimal places
- The user doesn't care if the calculator doesn't work on browsers other than the latest version of Chrome.
- The user's monitor's resolution is at least 1280px x 1024 px

### Requirements Description

#### Requirements

##### Required Capabilities

1. The user can add two numbers
1. The user can subtract two numbers
1. The user can multiply two numbers
1. The user can divide two numbers
1. The user can use the calculator on the latest version of Chrome on Windows 7
1. The user can start a new calculation
1. The user can chain operations

##### Non-Functional Requirements

1. The implementation is based on Dojo Toolkit
1. The tests are written using QUnit
1. The UI is visually pleasing

##### Non-Requirements

1. The user can use the calculator on a browser other than the latest version of Chrome
1. The user can use the calculator on an operating system other than Windows 7
1. The user can perform operations beyond arithmetic
1. The user can store a value in memory for later use
1. The user can press the "equals" button repeatedly to repeat the previous operation
1. When the user enters an expression with more than two operands, operator precedence is applied