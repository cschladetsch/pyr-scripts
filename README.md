# PyR - Python Runner for Cross-Platform Scripts

📖 [Docs & diagrams](https://cschladetsch.github.io/pyr-scripts/)


A lightweight, cross-platform script runner that auto-discovers Python scripts in your project and provides a convenient CLI interface.

## Features

- **Auto-discovery**: Automatically finds Python scripts in `./scripts/` directory
- **Cross-platform**: Works on Windows, macOS, and Linux
- **Zero configuration**: Just drop it in your project and go
- **Smart execution**: Runs scripts with proper Python module loading
- **Built-in help**: Shows available scripts and their descriptions

## Usage

```bash
# Show help and available scripts
./pyr --help

# List all discovered scripts  
./pyr --list

# Scan scripts directory
./pyr --scan

# Run a script
./pyr <script_name> [args...]
```

## Setup

1. Copy `pyr` to your project root
2. Make it executable: `chmod +x pyr` (Linux/macOS)
3. Create a `scripts/` directory
4. Add Python scripts to `scripts/`
5. Add `__init__.py` to make it a package

## Example Project Structure

```
my-project/
├── pyr                 # This script runner
├── scripts/
│   ├── __init__.py    # Required for Python package
│   ├── build.py       # Build script
│   ├── test.py        # Test runner
│   ├── deploy.py      # Deployment script
│   └── docker.py      # Docker management
└── ...
```

## Script Requirements

Scripts should be standard Python modules with:
- A `main()` function or `if __name__ == '__main__'` block
- Optional docstring for description (first line used in help)
- Proper argument parsing if needed

## Cross-Platform Compatibility

- Uses `#!/usr/bin/env python3` shebang for Unix systems
- Fallback to `python pyr` on Windows
- Path handling works across all platforms
- Process execution handles platform differences

## Examples

```bash
# Build the project
./pyr build --release

# Run tests with coverage
./pyr test --coverage

# Start development environment
./pyr docker start --dev

# Deploy to staging
./pyr deploy staging
```