### Architectural Design Description
#### Architecture diagram
![Architecture diagram](https://dl.dropboxusercontent.com/u/1085829/calculator/architecture3.png "Architecture diagram")

The arrows represent dependencies.
#### Overview

##### Separation of concerns
- HTML is used to define the existence of DOM elements.
- LESS is used to define the physical characteristics of DOM elements.
- JavaScript and Dojo are used to manage module dependencies, define classes, and attach event handlers to DOM elements.
- startCalculator.js creates a Calculator object and attaches DOM event handlers.
- NumberAsText.js is a class that represents the number objects used by Calculator.js. This class makes it easy to add methods such as getPrecision(), and to manipulate the number as a string.
- Display.js is how Calculator.js interacts with the DOM element that represents the calculator's display.
- The Operator enum is just meant to improve readability over using integers to track state.

#### Distribution

To share the calculator with others, I will copy the code to my Dropbox's Public folder.

#### Third Party Dependencies

- Dojo Toolkit, used to define and load modules, define classes, and attach event handlers to DOM elements
- QUnit, used for unit tests
- LESS, used to simplify CSS development using variables and mixins

### Alternate Architectural Designs Considered

#### Alternate Design #1
![Architecture diagram](https://dl.dropboxusercontent.com/u/1085829/calculator/architecture1.png "Architecture diagram")

The arrows represent dependencies.

##### DisplayModel.js and DisplayView.js
![Display](https://dl.dropboxusercontent.com/u/1085829/calculator/display.png "Display")

The intent to separate the view from the model was to make it easy to:

1. add views later on, and
2. test the view and model separately

##### Operator.js
The intent to define the operators in a single module was to make it easy to:

1. add or remove operations later on, and 
2. test the Operator module separately from the rest of the calculator

The Operator module is implemented to act like an enum of functions.

##### Why I didn't go with this design

I encountered [Issue #1](https://github.com/andrewaliu/calculator/issues/1) and [Issue #3](https://github.com/andrewaliu/calculator/issues/3), and to resolve them using this architecture would significantly increase the code's complexity.

#### Alternate Design #2

I considered using a search engine's API, e.g., DuckDuckGo's Instant Answer API, to perform the actual calculation and return the result as a JSON object. Using a search engine's API would take care of issue like floating point arithmetic limitations, and it would allow me to focus on the GUI design.

##### Why I didn't go with this design

- When I tried using the search engine's API I encountered an Access-Control-Allow-Origin error because I was trying to access the search engine API from localhost. This wasn't an issue I wanted to deal with in this exercise. 
- It felt a bit like cheating to use a 3rd party API to perform the calculation. I wanted to see if I could address floating point arithmetic's limitations myself.