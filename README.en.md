# Path

[Português](README.md) | **English**

A lightweight library for file and directory path manipulation, written entirely
in Hurtip.

## About

Path was developed to provide reusable functionality for textual path
manipulation without relying on native C or C++ implementations.

The project also contributes to the evolution of Hurtip by identifying real
language requirements through the development of independent libraries.

## Project Status

- **Status:** Experimental development temporarily paused.
- **Planned version:** `v0.1.0-alpha.1`.
- **Implementation progress:** 87.5%.
- **Implemented functions:** 7 out of 8.
- **Manually verified test cases:** 78 out of 78.

Development has been temporarily paused to prioritize improvements to array
manipulation capabilities in Hurtip.

See the [development documentation](docs/development-status.md) for more
information.

## Features

| Function         | Description                                 | Status      |
| ---------------- | ------------------------------------------- | ----------- |
| `filename()`     | Extracts the filename                       | Implemented |
| `extension()`    | Extracts the file extension                 | Implemented |
| `stem()`         | Extracts the filename without its extension | Implemented |
| `parent()`       | Returns the parent directory path           | Implemented |
| `join()`         | Combines two paths                          | Implemented |
| `hasExtension()` | Checks a file extension                     | Implemented |
| `isAbsolute()`   | Checks whether a path is absolute           | Implemented |
| `normalize()`    | Normalizes path components                  | Planned     |

## Usage Example

```hurtip
load "src/path.hurtip"

view(path.filename("/home/user/foto.png"))
view(path.extension("foto.png"))
view(path.stem("foto.png"))
view(path.parent("/home/user/foto.png"))
view(path.join("/home/user", "Downloads"))
view(path.hasExtension("foto.png", "png"))
view(path.isAbsolute("/home/user"))
```

## Compatibility

The initial implementation uses the features currently available in Hurtip and
follows the POSIX path format.

The library performs exclusively textual operations without directly accessing
or modifying the filesystem.

## Project Structure

```text
path/
├── docs/
│   └── development-status.md
├── examples/
├── src/
│   └── path.hurtip
├── tests/
│   └── path_test.hurtip
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.en.md
```

## Documentation

- [Official Path Wiki](https://github.com/Hurtip/path/wiki/Home-en)
- [Development status](docs/development-status.md)
- [Changelog](CHANGELOG.en.md)
- [Official Hurtip repository](https://github.com/Hurtip/Hurtip)

## Contributing

Contributions, suggestions, issue reports, and improvement proposals are
welcome.

Path is part of the development of the Hurtip library ecosystem.

## License

Distributed under the [MIT License](LICENSE).
