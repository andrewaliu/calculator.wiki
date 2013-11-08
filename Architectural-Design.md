### Architectural Design Description
#### Architecture diagram
![Architecture diagram](https://dl.dropboxusercontent.com/u/1085829/calculator/architecture.png "Architecture diagram")

The arrows represent dependencies.

#### Overview

##### Separation of concerns
1. HTML is used to define the existence of DOM elements
2. LESS is used to define the physical characteristics of DOM elements
3. JavaScript and Dojo are used to attach event handlers to DOM elements

##### DisplayModel.js and DisplayView.js
What's referred to as the display is shown below:

![Display](https://dl.dropboxusercontent.com/u/1085829/calculator/display.png "Display")

The intent to separate the view from the model was to make it easy to:

1. add views later on, and
2. test the view and model separately

I would've liked to complete an MVC-like pattern by implementing a controller, and by applying the pattern to the rest of the calculator.

##### Operator.js
The intent to define the operators in a single module was to make it easy to:

1. add or remove operations later on, and 
2. test the Operator module separately from the rest of the calculator

The Operator module is implemented to act like an enum of functions.

#### Distribution ####

The code will be copied into Dropbox's Public folder. Ideally, pushing changes to github would also push changes to end users. That would be something to look into.

#### Data Structures ####

I considered using a queue to store the operands and operators that make up an expression. This would allow the calculator to support operator precedence. I did not get a chance to investigate that option.

#### Third Party Dependencies ####

- Dojo Toolkit
- QUnit
  - qunit-assert-close: "This plugin for QUnit adds <code>close</code> and <code>notClose</code> assertion methods to test that a number is approximately equal (or not) to an expected number, within a given tolerance."
- LESS "extends CSS with dynamic behavior such as variables, mixins, operations and functions."

### Alternate Architectural Designs Considered ###

I considered using a search engine's API, e.g., DuckDuckGo's Instant Answer API, to perform the actual calculation and return the result as a JSON object. Using a search engine's API would allow me to focus on the GUI design, but I decided against it because:

1. when I tried it I encountered an Access-Control-Allow-Origin error because I was trying to access the search engine API from localhost, and 
2. it felt a bit like cheating