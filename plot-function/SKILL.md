---
name: plot-function
description: "Write a MATLAB function that produces a plot. Use when asked to implement, create, or write a MATLAB plotting function. Includes style rules and figure saving conventions."
---

When writing a MATLAB function that produces a plot, follow all rules from the `matlab-function` skill PLUS the rules below.

## Function Structure

Follow the same template as `matlab-function` (H1 with `%%%`, `arguments` block, `snake_case`).

**Plot functions must NOT call `plotFormat`, `set(gcf,'Name',...)`, or `printfig` internally.** Formatting and saving are handled externally by `mplot`.

A plot function should:
1. Create the figure and all plot elements
2. Return the figure handle as the first output (e.g., `fig = figure; ...`)

## The `mplot` Wrapper

All plot functions are called via `mplot(h, name, options)`, which handles:
1. `plotFormat` — applies LaTeX formatting and consistent font sizes
2. `set(h, 'Name', name)` — assigns the figure name (used as SVG filename)
3. `printfig(h, 'figures/', 'svg')` — saves to `figures/` as SVG

**Usage pattern at the call site:**
```matlab
fig = my_plot_function(data, ...);
mplot(fig, 'my_plot_name');
```

If `mplot` does not yet exist in the repo, flag this to the user and offer to create it before writing the plot function.

## Style Rules

- **Colors**: always use `DTUColors` for any color assignment. Never use MATLAB default color strings or hex codes directly.
- **Figure name** (passed to `mplot`): brief, informative, lowercase with underscores (e.g., `'conf_matrix_pair1'`, `'iou_distribution'`). Becomes the SVG filename.
- **No titles**: do not add `title(...)` calls — use axis labels instead.
- **Axis labels**: always include x and y axis labels.

## Reference Utilities (in rinor-matlab-tools/plotting/)
- `DTUColors` — returns DTU color palette
- `plotFormat(scale)` — applies LaTeX formatting and consistent font sizes
- `printfig(figs, printpath, type)` — saves figures; requires figure `Name` to be set
