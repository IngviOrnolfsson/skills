---
name: matlab-test
description: "Write a unit test script for a MATLAB function. Use when explicitly asked to test or validate a MATLAB function."
---

Write a test script named `test_<function_name>.m` in the same folder as the function.

Rules:
- Use plain `assert` statements with a descriptive error message string
- Test the **happy path** first (typical valid inputs → expected output)
- Add 2–3 **edge cases** that are likely to break (empty input, single row, mismatched labels, zero-duration events, etc.)
- Use small, hand-constructed inputs so the expected output is obvious by inspection
- When the function produces numeric/tabular output that is best understood visually (e.g. time series, distributions, matrices), add a plot at the end of the test script to illustrate the result. Use `mplot` for formatting and saving. These plots are for visual inspection only — they do not replace `assert` checks.
- No testing frameworks (no `matlab.unittest`) — just a script that runs top-to-bottom and prints `"All tests passed."` at the end

Example structure:
```matlab
% test_my_function.m — Unit tests for my_function

% Test 1: happy path
result = my_function(input);
assert(isequal(result, expected), 'Test 1 failed: happy path');

% Test 2: edge case
result2 = my_function(edge_input);
assert(isequal(result2, expected2), 'Test 2 failed: edge case description');

disp('All tests passed.');
```
