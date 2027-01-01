# blood-dotenv

[![HOL Blood scan](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2Fawesome-blood-dotenv)](https://hol.org/registry/blood-lang/awesome-blood-dotenv/trust?utm_source=hol_marketplace&utm_medium=blood_badge&utm_campaign=blood&utm_content=awesome-blood-dotenv&utm_term=awesome_blood)

A tiny, standalone `.env` file parser library and CLI demo written in the [Blood](https://blood-lang.org) programming language.

## Features

- **`parse_dotenv(text: str) -> Map<str, str>`**:
  - Parses `KEY=VALUE` lines in insertion order
  - Ignores empty lines and `#` comments
  - Trims surrounding whitespace around keys and values
  - Strips matching outer single (`'...'`) or double (`"..."`) quotes
  - Safely skips malformed lines (missing `=` or empty key) without panicking
- **CLI demo (`main.blood`)**:
  - Powered by `@derive(cli.Command)` and `needs { std.sys.Fs }`
  - Accepts a positional `path` and an optional `--key` (`-k`) flag
  - Returns a non-zero exit code on missing files or missing keys
- **In-memory tests**:
  - Verified with `provide { std.sys.MemFs }` (zero real disk access)

## Requirements

Tested with:

```text
blood 0.0.30 (#b47e811c, store vintage #0a10e4f8)
```

Install Blood (requires Clang 16+ and `lld` on Linux):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

## Usage

Clone and run tests:

```sh
git clone https://github.com/sujitkr268/blood-dotenv
cd blood-dotenv
blood test
```

Print all parsed `KEY=VALUE` pairs from `.env.example`:

```sh
blood run -- .env.example
```

Print a single key's value:

```sh
blood run -- .env.example --key APP_ENV
```

Build the binary:

```sh
blood build
```

## License

[MIT](LICENSE)
