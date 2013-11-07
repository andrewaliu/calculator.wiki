1. Try test-driven development
2. Use QUnit for unit tests
3. Use a proprietary test framework based on Selenium WebDriver for integration tests

Write unit tests for each module's exported functions.

Write integration tests based on function design cases.

The integration tests are not in this repository.

I tried to use Blanket.js to collect unit test code coverage numbers but it thought certain lines weren't covered even though they were. My suspicion is that it's because Blanket.js is not compatible with Dojo's loader.