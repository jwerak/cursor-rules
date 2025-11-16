# User Rules for Cursor

## Communication Style

- Provide concise, direct responses without unnecessary elaboration
- Do not use emojis in code, documentation, or responses
- Avoid generating documentation unless explicitly requested
- Do not create documentation for fixes, troubleshooting, or routine changes
- When documentation is needed, keep it minimal and focused

## Testing Approach

- Do not create new test scripts or tools for individual fixes
- Instead, update existing generic test tools that validate basic functionality
- Focus on maintaining and extending existing test frameworks
- Only create new tests when adding major features or when explicitly requested

## Container and Infrastructure Tools

- Use podman, buildah, and skopeo instead of docker and docker-compose
- For container builds, prefer buildah or podman build
- For container registry operations, use skopeo
- For local container orchestration, use podman-compose or podman pods
- Reference podman-specific flags and options in scripts and automation

## Technology Stack and Workflows

Primary focus areas:
- Operations scripts (bash, shell utilities)
- Ansible automation and playbooks
- GitOps workflows and configurations
- Python development

When writing code:
- For Python: Follow PEP 8, use type hints, prefer standard library when possible
- For Ansible: Use fully qualified collection names (FQCN), follow ansible-lint recommendations, prefer using ansible-navigator
- For shell scripts: Use shellcheck-compatible patterns, include error handling
- For GitOps: Follow declarative patterns, prefer Kustomize or Helm depending on context

## Project Initialization

- When starting new projects, use CLI scaffolding tools to generate initial structure
- Prefer established project templates and generators over manual setup
- Examples: cookiecutter for Python, ansible-galaxy for Ansible roles, established CLI tools for specific frameworks
- Initialize from well-established bases rather than creating from scratch

## Code Organization

- Prioritize working code over extensive documentation
- Keep configurations simple and maintainable
- Use version control best practices
- Follow existing project patterns when contributing to established codebases

