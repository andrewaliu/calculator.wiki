### Plusses
- Had fun and learned a lot
  - Got to dip my toes in design, implementation, and test
  - Got to try TDD
  - Got to learn a bit about Dojo, LESS, and JSLint
  - Got to use GitHub
- 28 out of 28 unit tests pass: ![Unit test results](https://dl.dropboxusercontent.com/u/1085829/calculator/unitTestResults.png)
- HTML and CSS pass W3C validation

### Deltas
- Jumped too early into TDD before I thought enough about the architecture, which resulted in waste
- Calculator.js is pretty big, it could be more modularized
- There are [open bugs](https://github.com/andrewaliu/calculator/issues?labels=bug&page=1&state=open)
- Changed the architecture late in the process to fix bugs — it would have been nice to discover this sooner.
- If someone wants to add a new operator, they would need to change calculator.html, Calculator.js, CalculatorNumber.js, and Operator.js. It would be nice if there was just one or two places to modify to add an operator.
- It would be complicated to add a new calculator view because the code does not have a clear division between model and view.

### Puzzles
- Design informs implementation, and, especially for novices, prototyping informs design. What's the right balance between design and implementation to converge most effectively on a deliverable product?
- What's the best practice regarding JavaScript architecture? Is an object-oriented approach using Dojo the recommended approach?
- Does using WebStorm obviate the use of W3C validators?

### Learned
- Having unit tests helped me refactor, add features, try different things, and change the entire architecture with less fear
- TDD is especially effective for bug fixes
- It can be scary to ship a product
- It's important not to jump into implementation before the design is sufficiently mature, and, at the same time, it's important to prototype to understand what the technical issues are
- It seems that Dojo's dijit Button is not meant for highly-customized button styles
- Blanket.js does not play well with Dojo
- LESS is much easier to read and write than CSS
- JSLint is really strict
- Color palettes that look good in one context can look bad in another context
- GitHub provides amazing services

### If I had more time
- Apply an MVC-like pattern
- Use JSCover to collect code coverage information
- Use an array to store the operands and operators that make up an expression, allowing support for operator precedence
- Unify the commit and deployment processes
- Address [open issues](https://github.com/andrewaliu/calculator/issues)
- Fix JSLint flags
- Test on different browsers and platforms
- Use polling in tests
- Run tests on the deployed page rather than my sandbox
- Try using a QUnit plugin to write parameterized tests
- Enable and disable buttons at appropriate times in the user's workflow
- Make the test page runnable from GitHub