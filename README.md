# JSON Fixer

A fast, free JSON formatter, validator and repair tool that runs entirely in your browser. Nothing is uploaded.

**Live version: https://benwelshmain-ctrl.github.io/json-fixer/**

## What it does

- **Formats** JSON with 2-space, 4-space or tab indents, or **minifies** it
- **Validates** and points to the exact line and column of an error, with a plain-English reason
- **Fixes** the usual mistakes in one click (Fix & format)
- **Colours** keys, strings, numbers and true/false/null in the result
- **Keeps big numbers exact**, so values like `12345678901234567890` are never rounded
- Optional **sort keys** A to Z
- Works offline and has a dark mode

## What Fix & format repairs

| Problem | Example |
| --- | --- |
| Trailing commas | `[1, 2,]` |
| Comments | `// note` and `/* note */` |
| Single or curly quotes | `'text'`, `"text"` |
| Unquoted keys | `{name: "Ada"}` |
| Python or JavaScript values | `True`, `None`, `undefined` |
| Missing commas | `[1 2 3]` |
| Markdown code fences | text copied from a chat, wrapped in three backticks |
| Line breaks inside strings | a raw newline in a quoted value |

Before:

```
// user record
{ name: 'Ada', tags: ['math', 'code',], active: True }
```

After:

```json
{
  "name": "Ada",
  "tags": [
    "math",
    "code"
  ],
  "active": true
}
```

If something can't be repaired safely (for example a string that never closes), it tells you where the problem is instead of guessing.

## Privacy

Everything runs locally in your browser. There are no servers, no tracking and no network requests.

## Use it

- Open the live version above, or
- download `index.html` and double-click it. It is a single file with no dependencies.

## Contributing

Bug reports and ideas are welcome in the issues. If a repair gives a wrong result, please include the input that caused it.

## License

MIT. See `LICENSE`.
