### Architectural Design Description
#### Architecture diagram
![Architecture diagram](https://dl.dropboxusercontent.com/u/1085829/calculator/architecture.png "Architecture diagram")

### Separation of concerns
1. HTML is used to define the existence of DOM elements
2. LESS is used to define the physical characteristics of DOM elements
3. JavaScript and Dojo are used to attach event handlers to DOM elements

### Display
What's referred to as the display is shown below:

![Display](https://dl.dropboxusercontent.com/u/1085829/calculator/display.png "Display")

#### Overview ####

The architectural design considerations include testability and extensibility. For example, developers should be able to
easily add and test new operations, or add and test new views that use the same model.

#### Distribution ####

#### Component/Module Design ####

#### Interface Design ####

#### Class Design ####

#### Algorithms ####

#### Data Structures ####

#### Use of existing components and libraries ####

#### Implementation language(s) selected ####

#### File and system organization ####

### Architectural Design Special Considerations ###

#### Testability ####

#### Third Party Dependencies ####

The architecture uses the Dojo Toolkit and QUnit.

#### Scalability and Performance ####

### Alternate Architectural Designs Considered ###
[Provide a list of alternate architectural designs considered and why they were rejected (e.g. cost/benefit analysis).]


* Search engine API DuckDuckGo

## Open Issues ##
* [List any notable risks, constraints, assumptions, etc.]