1. Try test-driven development
1. Write QUnit tests for module APIs
1. Write QUnit tests for GUI interactions based on functional design cases
1. Use JSLint to validate JavaScript code

I tried to use Blanket.js to collect unit test code coverage numbers but it thought certain lines weren't covered even though they were. My suspicion is that it's because Blanket.js is not compatible with Dojo's loader.