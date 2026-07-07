# Contributing to n8n AI Automation Collection

Thank you for your interest in contributing! This guide will help you get started.

## How to Contribute

### Adding a New Workflow

1. **Fork** the repository
2. **Create** a new branch: `git checkout -b feat/workflow-name`
3. **Add** your workflow in the appropriate category folder
4. **Include** the following files:
   - `workflow.json` — The exported n8n workflow
   - `README.md` — Documentation following our template
   - `assets/` — Screenshots (optional)
5. **Update** the root README.md with your workflow entry
6. **Submit** a Pull Request

### Workflow Documentation Requirements

Every workflow README must include:

- Description (1 paragraph)
- Features list
- Use cases
- Workflow overview
- Mermaid architecture diagram
- Tech stack
- APIs used table
- Required credentials
- Installation instructions
- Configuration guide
- Example input/output
- Status badge
- Future improvements

### Code Quality Standards

- All workflow JSON files must be valid and importable in n8n
- Remove any hardcoded credentials or personal data before submitting
- Test your workflow before submitting
- Use descriptive node names in your workflows

### Reporting Issues

- Use the [Issue Template](.github/ISSUE_TEMPLATE.md)
- Include the workflow name and category
- Describe the expected vs. actual behavior
- Include n8n version information

### Suggesting Improvements

- Open a Discussion or Issue with the `enhancement` label
- Describe the improvement and its business value
- Reference the affected workflow(s)

## Development Setup

1. Clone the repository
2. Set up a local n8n instance
3. Import the workflow you want to modify
4. Make your changes and test
5. Export the updated workflow
6. Submit your PR

## Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
