# Templating

DotR supports templating using the [Tera](https://keats.github.io/tera/) template engine, allowing you to create dynamic configuration files that adapt to different environments using variables.

## Overview

When you deploy dotfiles, DotR automatically detects template syntax and processes files through the Tera template engine. Templates have access to all variables from:

- Environment variables (e.g., `HOME`, `USER`)
- Config variables from `config.toml`
- Package variables from the package's `[packages.name.variables]` section
- Profile variables from the active profile's `[profiles.name.variables]` section
- User variables from `.uservariables.toml` (highest precedence)
- Prompted values (collected interactively and saved to `.uservariables.toml`)

## Template Syntax

DotR detects Tera template syntax automatically:

- `{{ variable }}` - Variable expressions
- `{% statement %}` - Control structures (if, for, etc.)
- `{# comment #}` - Comments
- `{{- variable -}}` - Expressions with whitespace control
- `{%- statement -%}` - Statements with whitespace control

## Basic Example

**config.toml:**
```toml
[variables]
EDITOR = "nvim"
TERMINAL = "alacritty"
```

**dotfiles/f_bashrc:**
```bash
# Bash configuration
export EDITOR="{{ EDITOR }}"
export TERMINAL="{{ TERMINAL }}"
export PATH="$HOME/.local/bin:$PATH"

# Using environment variables
# User: {{ USER }}
# Home: {{ HOME }}
```

**Deployed result:**
```bash
# Bash configuration
export EDITOR="nvim"
export TERMINAL="alacritty"
export PATH="$HOME/.local/bin:$PATH"

# Using environment variables
# User: john
# Home: /home/john
```

## Complex Variables

Use nested structures and arrays in templates:

**config.toml:**
```toml
[variables.git]
name = "John Doe"
email = "john@example.com"

[variables]
editors = ["vim", "nvim", "emacs"]
```

**Template:**
```bash
# Git configuration
git config --global user.name "{{ git.name }}"
git config --global user.email "{{ git.email }}"

# Available editors: {% for editor in editors %}{{ editor }} {% endfor %}
```

## Control Structures

**Conditionals:**
```bash
{% if EDITOR == "nvim" %}
alias vim=nvim
{% elif EDITOR == "vim" %}
export VIMINIT="source ~/.vimrc"
{% endif %}
```

**Loops:**
```toml
[variables]
git_aliases = ["co", "br", "st"]
```

```bash
{% for alias in git_aliases %}
alias g{{ alias }}="git {{ alias }}"
{% endfor %}
```

## How Templating Works

1. **Detection**: DotR scans your dotfiles for Tera syntax when deploying
2. **Variable Loading**: Merges environment variables, config variables, and user variables (with precedence)
3. **Automatic Processing**: Templated files are automatically compiled during deployment
4. **Skip Backup**: Templated packages are not backed up during `dotr update` since they're dynamically generated

## Using User Variables in Templates

User variables are perfect for machine-specific or sensitive values:

**.uservariables.toml:**
```toml
SECRET_KEY = "prod-secret-key"
API_ENDPOINT = "https://api.production.com"

[github]
token = "ghp_xxxxxxxxxxxxx"
username = "myusername"
```

**Template:**
```bash
# API Configuration
export API_KEY="{{ SECRET_KEY }}"
export API_URL="{{ API_ENDPOINT }}"

# GitHub
export GITHUB_TOKEN="{{ github.token }}"
export GITHUB_USER="{{ github.username }}"
```

This keeps sensitive data out of your version-controlled `config.toml`.

## Using Package Variables in Templates

Package variables allow different packages to use the same template pattern with different values:

**config.toml:**
```toml
[packages.nvim]
src = "dotfiles/nvim"
dest = "~/.config/nvim/"

[packages.nvim.variables]
PLUGIN_MANAGER = "lazy.nvim"
THEME = "tokyonight"

[packages.vim]
src = "dotfiles/vim"
dest = "~/.vim/"

[packages.vim.variables]
PLUGIN_MANAGER = "vim-plug"
THEME = "gruvbox"
```

**Template (dotfiles/nvim/init.lua):**
```lua
-- Plugin manager: {{ PLUGIN_MANAGER }}
-- Theme: {{ THEME }}

vim.cmd('colorscheme {{ THEME }}')
```

Each package gets its own values when deployed!

## Using Profile Variables in Templates

Profile variables change based on which profile is active, perfect for environment-specific configurations:

**config.toml:**
```toml
[profiles.work]
dependencies = ["git"]

[profiles.work.variables]
GIT_EMAIL = "work@company.com"
GIT_NAME = "John Doe (Work)"
SSH_KEY = "~/.ssh/id_rsa_work"

[profiles.home]
dependencies = ["git"]

[profiles.home.variables]
GIT_EMAIL = "personal@email.com"
GIT_NAME = "John Doe"
SSH_KEY = "~/.ssh/id_rsa_personal"
```

**Template (dotfiles/git/config):**
```ini
[user]
    name = {{ GIT_NAME }}
    email = {{ GIT_EMAIL }}

[core]
    sshCommand = ssh -i {{ SSH_KEY }}
```

Deploy with different profiles:
```bash
# Deploy with work profile
dotr deploy --profile work

# Deploy with home profile
dotr deploy --profile home
```

The same template produces different outputs based on the active profile!

## Using Prompted Values

Prompts allow you to collect sensitive or machine-specific values interactively. These values are automatically saved and can be used in templates.

**Define prompts:**
```toml
[prompts]
API_KEY = "Enter your API key"

[profiles.work.prompts]
JIRA_TOKEN = "Enter your Jira API token"
WORK_EMAIL = "Enter your work email"

[packages.aws.prompts]
AWS_ACCESS_KEY = "Enter your AWS access key"
AWS_SECRET_KEY = "Enter your AWS secret key"
```

**Use in templates:**
```bash
# API Configuration
export API_KEY="{{ API_KEY }}"

# Work-specific (only with --profile work)
export JIRA_TOKEN="{{ JIRA_TOKEN }}"
export WORK_EMAIL="{{ WORK_EMAIL }}"

# AWS credentials (only when deploying aws package)
export AWS_ACCESS_KEY_ID="{{ AWS_ACCESS_KEY }}"
export AWS_SECRET_ACCESS_KEY="{{ AWS_SECRET_KEY }}"
```

**First deployment prompts interactively:**
```bash
$ dotr deploy --profile work

Enter your API key
>>> sk_live_123abc...

Enter your Jira API token
>>> xyz789token...

Enter your work email
>>> john@company.com

[INFO] Saved prompts to .uservariables.toml
```

**Values are reused on subsequent runs** - no re-prompting needed!

Prompted values have the same precedence as user variables (highest), so they override all other variable sources.

## Best Practices

- Use templates for configuration files that change between machines
- Store sensitive data (API keys, passwords) in `.uservariables.toml` or use prompts
- Use config variables for shared settings across machines
- Use package variables for package-specific settings
- Use profile variables for environment-specific settings (work vs home)
- Use prompts for interactive collection of secrets and credentials
- Use user variables to override config or package values for specific machines
- Test templates after changes with `dotr deploy` or `dotr diff`
- Use comments to document template logic

## Further Reading

For complete Tera syntax and features, see the [Tera documentation](https://keats.github.io/tera/docs/).
