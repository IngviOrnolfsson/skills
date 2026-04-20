---
name: matlab-function
description: "Write a new MATLAB function following project conventions. Use when asked to implement, create, or write, change, update, simplify, or refactor any MATLAB function."
---

When writing a MATLAB function, follow these steps:

1. **Read the plan**: Check `VAD-validation/IPU-labeling-plan.md` and relevant existing functions for context before writing anything.

2. **Follow the function template exactly**:
   ```matlab
   function [out1, out2] = function_name(arg1, arg2, opts)
   %%% Brief 1-3 line description of the function's purpose.
   arguments
       % Description of the argument
       arg1 (size) type

       % Description of the next argument
       arg2 (size) type

       % Description of the optional argument (name-value)
       opts.opt1 (size) type = default_value
   end
   % implementation — access via opts.opt1
   end
   ```
   - H1 line uses `%%%` (three percent signs)
   - Each argument has a `% comment` on the line immediately above it
   - Blank line between arguments in the `arguments` block
   - `snake_case` for all function and variable names
   - **Optional arguments**: If there are more than 2, these go in an `opts` struct as the last parameter, using `opts.name` syntax in the `arguments` block — this enables name-value call syntax: `function_name(a, b, opt1=val)`. If there are only 1–2 optional parameters, these can be separate arguments with default values.

3. **Use `arguments` blocks for all inputs** — mandatory args listed first, then `opts.*` fields for all optional parameters. Never use `nargin`/`varargin` for optional inputs.

   Use the `{validators}` curly-brace syntax for value constraints beyond size/type:
   ```matlab
   arguments
       % Threshold between 0 and 1
       threshold (1,1) double {mustBeInRange(threshold, 0, 1)}

       % Non-empty string scalar
       label (1,1) string {mustBeNonempty}

       % Must be one of the allowed values
       opts.method (1,1) string {mustBeMember(opts.method, ["mean","median"])} = "mean"
   end
   ```
   Common validators: `mustBeNonempty`, `mustBePositive`, `mustBeInteger`, `mustBeInRange`, `mustBeMember`, `mustBeFile`.

4. **Add a brief one-line `%` comment above each logical code block** (e.g. above an `if`, `for`, or group of related statements). Comments should describe *what* the block does, not restate the code.

5. **Place the file correctly**:
   - Format utilities → `VAD-tools/`
   - Validation logic → `VAD-validation/functions/ipu-approach/`

6. **After writing**, check for:
   - Correct H1 line with `%%%`
   - All arguments documented
   - No hardcoded constants that should be parameters
   - No hardcoded label counts or vocabularies
