### Functional Design Description

#### Overview

The product is a GUI shown in a web browser. No user-facing API is included.

#### Main Functional Design Description

##### GUI Design Description

###### Mockup
Created using [mockingbird](https://gomockingbird.com/).

![Mockup](https://dl.dropboxusercontent.com/u/1085829/calculator/calculatorMockUp.png "Mockup")

###### Design considerations
The intent is for users to interact with the calculator primarily from 
left to right.

Each set of buttons serves a different purpose. For example, the set of buttons related to entering operands is 
distinct from the set of buttons related to entering an operator.

The top row of digits buttons consists of 1-2-3 instead of 7-8-9 because
[this article](http://abcnews.go.com/Technology/story?id=119296&page=1) says that a Bell Labs study
concluded that a layout "with 1-2-3 in the top row was the easiest for people to master."

We will consider colors from top-rated palettes at [COLOURlovers](http://www.colourlovers.com/palettes/most-loved/all-time/meta).

##### Other design considerations
- A distinct visual affordance should be shown for button mouseover.
- A distinct visual affordance should be shown for button mousedown.

##### Design Cases

1. When the user presses CLEAR, the calculator displays "0"
1. 1 + 4 = 5
1. 5 - 9 = -4
1. 2 * 7 = 14
1. 3 / 2 = 1.5
1. 3 / 2 + 8 * 5 - 6 = 41.5
1. When the user presses "1" then "+/-", the calculator displays "-1". When the user presses "+/-" again, the calculator displays "1".
1. When the user presses "3", ".", "9", the calculator displays "3.9"
1. 3 / -2 = -1.5, then + 5 = 3.5, then * 7 = 24.5

##### Caveats/Limitations

The following design cases are not supported.

###### Decimal point display

When the user presses "3." or "3.0", the calculator should display "3." and "3.0", respectively, but instead it displays "3" without the trailing dot. This is because the display model is implemented as a number, so when the user enters "." followed by any number of zeros, we do not update the number stored in the display model because the value of the number has not changed. Then we use JavaScript's default type conversion to convert that number to a string. So, in this case, the string representation is still "3". Then if the user enters a non-zero number, e.g., "5", then the calculator's display will suddenly change from "3" to "3.5".

One way to address this issue is to implement the display model using a string instead of a number. That way, when the user enters ".", we can append a dot to the display model and have the dot reflected in the display view.

###### Operator precedence

When the user presses "3 + 2 * 7 =", the calculator will perform the addition before the multiplication, when instead the multiplication should be performed first. One way to address this is to store the operands and operators in an array and write functions that extracts operators and operands in order of precedence out of that array.

###### Repeat last operation

Pressing equals a second time does not repeat the last operation.

#### Testability

To help ensure the product is high-quality, I will do the following:

1. Use JSLint to validate JavaScript code
1. Use [ECMAScript 5's strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/Strict_mode) to turn silent errors into throw errors.
1. Use the W3C Markup Validation Service to validate HTML code
1. Strive to abide by the test-driven development process
1. Strive for at least 90% line coverage from unit tests
1. Use [Blanket.js](http://blanketjs.org/) to collect code coverage information
1. Write model tests
1. Write view tests

##### GUI Testability

If the final artifact involves creating a GUI, ensure that it is designed to be accessible and 'useable' by the automated test infrastructure. Review the GUI [http://inside-files/dev/tools/tia/teststandards/GuiTesting.shtml testing guidelines].

#### Known Edge Cases
[Describe any situations where the user has a valid, although uncommon use case.

For example:
* Cancel Behavior
* Ill-conditioned input
* Singleton dimensions
* NaN, Inf behavior
* Missing data
* Large scale data
* Empty case]

### Alternate Functional Designs Considered
[Provide a list of alternate functional designs considered and why they were rejected.

Reasons why you may have an alternate design include:
* Changed requirements
* Design review  feedback is incorporated
* Cost/benefit analysis
* Schedule constraints