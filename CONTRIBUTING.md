# Contributing to CTR Prediction Project

Thank you for your interest in contributing to this project!

## Development Setup

1. Fork the repository
2. Clone your fork: `git clone <your-fork-url>`
3. Create a virtual environment: `python -m venv venv`
4. Activate the virtual environment:
   - macOS/Linux: `source venv/bin/activate`
   - Windows: `venv\Scripts\activate`
5. Install dependencies: `pip install -r requirements.txt`
6. Install pre-commit hooks (if available): `pre-commit install`

## Code Style

- Follow PEP 8 style guide for Python code
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Comment complex logic

## Notebook Guidelines

- Clear markdown explanations between code cells
- Remove unnecessary output cells before committing
- Keep notebooks focused and well-organized
- Use consistent formatting

## Testing

Before submitting changes:
- Ensure all notebooks run without errors
- Verify that visualizations generate correctly
- Test with sample data if possible

## Submitting Changes

1. Create a feature branch: `git checkout -b feature/your-feature-name`
2. Make your changes
3. Commit with clear messages: `git commit -m "Add: description"`
4. Push to your fork: `git push origin feature/your-feature-name`
5. Create a pull request

## Commit Message Guidelines

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Prefix with type: `Add:`, `Fix:`, `Update:`, `Remove:`, `Refactor:`, `Docs:`

