# myst_side_by_side

A MyST markdown plugin that adds a directive to embed external notebook cells in a side-by-side layout, showing code and results in a PDF-friendly format.

## Installation

```bash
npm install myst-side-by-side
```

Or add to your `myst.yml`:

```yaml
project:
  plugins:
    - myst-side-by-side
```

## Usage

Use the `side-by-side` directive to display notebook cells with code on the left (in a card) and output on the right:

```markdown
::::{side-by-side} #my-cell-id
Caption text goes here
::::
```

Or with the caption option:

```markdown
::::{side-by-side} #my-cell-id
:caption: My figure caption
::::
```

NOTE: use with https://github.com/jan-david-fischbach/mystmd/commit/744dbe01c8cfee2bca4c048440b24575cf23f479 to avoid typst syntax errors

## How it works

The directive transforms your input into the following MyST structure:

```markdown
:::::: {figure}

::::: {figure}
::::{card}
:::{embed} #my-cell-id
:remove-output: true
:remove-input: false
:::
::::
:::::

:::: {figure}
:::{embed} #my-cell-id
:remove-output: false
:remove-input: true
:::
::::

Caption text
::::::
```

This creates:
- An outer figure container
- Left side: A figure with a card containing the code (input only, no output)
- Right side: A figure containing the output (output only, no input)
- Optional caption at the bottom

## Development

### Handling notebook cells with multiple outputs

If a notebook cell emits both figure output and text/stream output, static exports can include both. For robust PDF builds, enable output filtering in your `myst.yml`:

```yaml
project:
  settings:
    output_matplotlib_strings: remove
    output_stdout: remove
    output_stderr: remove-warn
```

This keeps the side-by-side output panel focused on figure output when available.

Build the plugin:

```bash
npm run build
```

Run tests:

```bash
npm test
```

### Testing the Plugin

See [TESTING.md](TESTING.md) for detailed instructions on how to verify the plugin works correctly with a real MyST project.

Quick test:
```bash
npm run build
cd test-project
myst build --all
python3 verify_plugin.py
```

## License

MIT
