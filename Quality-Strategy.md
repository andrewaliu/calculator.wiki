To help ensure the product is high-quality, I will do the following:

1. Use JSLint to validate JavaScript code
1. Use [ECMAScript 5's strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions_and_function_scope/Strict_mode) to turn silent errors into throw errors.
1. Use the W3C Markup Validation Service to validate HTML code
1. Use the W3C CSS Validation Service to validate LESS code
1. Strive to abide by the test-driven development process
1. Write API and GUI tests, starting with the functional design cases
1. Bash on Windows, Linux, and Mac

In order to simulate users clicking on buttons, the test runner .html file includes an iframe that contains the calculator .html file. The iframe is made invisible so it does not clutter the test report. This setup enables tests to "click" the calculator's buttons by calling the element's <code>click()</code> method.