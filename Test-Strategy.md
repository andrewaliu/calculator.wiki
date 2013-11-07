1. Try test-driven development
2. Use QUnit for unit tests
3. Use Selenium WebDriver for integration tests

For proprietary reasons, the integration tests are not in this repository.

I tried to use Blanket.js to collect unit test code coverage numbers but it thought certain lines weren't covered even though they were. My suspicion is that it's because Blanket.js is not compatible with Dojo's loader.