# UV Cheatsheet

UV is a fast Python package installer and resolver, written in Rust. It's designed to be a drop-in replacement for pip, with significant performance improvements.

## Installation

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify installation
uv --version
```

## Virtual Environments

### Creating Virtual Environments

```bash
# Create a new virtual environment
uv venv

# Create a virtual environment in a specific directory
uv venv .venv

# Create a virtual environment with a specific Python version
uv venv --python=3.11
```

### Activating Virtual Environments

```bash
# On Unix/macOS
source .venv/bin/activate

# On Windows
.venv\Scripts\activate
```

## Package Management

### Installing Packages

```bash
# Install a single package
uv pip install requests

# Install multiple packages
uv pip install requests pandas numpy

# Install from requirements.txt
uv pip install -r requirements.txt

# Install with specific version
uv pip install requests==2.31.0

# Install with version constraints
uv pip install "requests>=2.31.0,<3.0.0"
```

### Uninstalling Packages

```bash
# Remove a package
uv pip uninstall requests

# Remove multiple packages
uv pip uninstall requests pandas
```

### Updating Packages

```bash
# Update a specific package
uv pip install --upgrade requests

# Update all packages
uv pip install --upgrade -r requirements.txt
```

## UVX Command

The `uvx` command is a utility for running Python scripts with the correct virtual environment.

### Basic Usage

```bash
# Run a Python script
uvx script.py

# Run with arguments
uvx script.py arg1 arg2

# Run with environment variables
uvx --env-file .env script.py
```

### Common Options

```bash
# Run in development mode
uvx --dev script.py

# Run with specific Python version
uvx --python=3.11 script.py

# Run with specific virtual environment
uvx --venv .venv script.py
```

## Project Initialization

### Creating a New Project

```bash
# Initialize a new project with a virtual environment
uv init

# Initialize with specific Python version
uv init --python=3.11

# Initialize with requirements
uv init --requirements requirements.txt
```

### Managing Dependencies

```bash
# Generate requirements.txt
uv pip freeze > requirements.txt

# Install development dependencies
uv pip install -r requirements-dev.txt

# Install editable mode (for development)
uv pip install -e .
```

## Best Practices

1. Always use virtual environments for project isolation
2. Keep your `requirements.txt` up to date
3. Use version constraints for reproducible builds
4. Use `uvx` for running scripts to ensure correct environment
5. Consider using `uv pip compile` for generating locked requirements

## Performance Tips

- UV is significantly faster than pip for package installation
- Use `uv pip install --no-deps` when you don't need to resolve dependencies
- Consider using `uv pip install --system` for system-wide installations
- Use `uv pip install --no-cache` to skip the cache when needed

## Troubleshooting

```bash
# Clear UV cache
uv cache clean

# Show detailed installation logs
uv pip install -v requests

# Check for conflicts
uv pip check
```
