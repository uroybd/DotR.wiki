# Configuration

DotR uses a `config.toml` file to manage your dotfiles configuration. This file is automatically created when you run `dotr init` and contains all the information needed to track, deploy, and update your dotfiles.

## Configuration File Structure

The `config.toml` file has three main sections:

```toml
banner = true

[variables]
EDITOR = "vim"
SHELL = "/bin/zsh"

[packages.f_bashrc]
src = "dotfiles/f_bashrc"
dest = "~/.bashrc"

[packages.d_nvim]
src = "dotfiles/d_nvim"
dest = "~/.config/nvim"
dependencies = ["f_vimrc"]
```

## Configuration Options

### Banner

```toml
banner = true
```

Controls whether DotR displays a banner when running commands. Set to `true` or `false`.

### Variables

Variables allow you to define custom values that can be used in your templated dotfiles. DotR supports five types of variables with different precedence levels:

1. **Environment variables** - Automatically available (lowest precedence)
2. **Config variables** - Defined in `config.toml` (low precedence)
3. **Package variables** - Defined per package in `config.toml` (middle-low precedence)
4. **Profile variables** - Defined per profile in `config.toml` (middle-high precedence)
5. **User variables** - Defined in `.uservariables.toml` (highest precedence)

#### Config Variables (`config.toml`)

Variables in `config.toml` are tracked in version control and shared across machines:

```toml
[variables]
EDITOR = "vim"
SHELL = "/bin/zsh"
TERMINAL = "alacritty"
```

#### User Variables (`.uservariables.toml`)

User variables are machine-specific and automatically gitignored. Use them for sensitive data or local overrides:

**.uservariables.toml:**
```toml
# Machine-specific or sensitive variables
SECRET_KEY = "my-secret-key"
API_TOKEN = "token-12345"
DATABASE_PASSWORD = "password123"

# Override config variables for this machine
EDITOR = "nvim"  # Overrides config.toml value
```

**Key Features:**
- Automatically created in `.gitignore` during `dotr init`
- Overrides variables from `config.toml` and environment
- Perfect for secrets, API keys, and machine-specific settings
- Not saved to `config.toml` when you modify configuration

#### Complex Variables

Both config and user variables support arrays and nested tables:

```toml
[variables]
# Simple values
EDITOR = "nvim"
TERMINAL = "alacritty"

# Arrays
favorite_langs = ["Rust", "Python", "JavaScript"]
git_aliases = ["co", "st", "br"]

# Nested tables
[variables.git]
name = "John Doe"
email = "john@example.com"
signingkey = "ABC123"

[variables.paths]
home = "~"
config = "~/.config"
local = "~/.local"
```

#### Package Variables

Package variables are specific to individual packages and override config variables but not user variables:

```toml
[packages.nvim]
src = "dotfiles/nvim"
dest = "~/.config/nvim/"

[packages.nvim.variables]
PLUGIN_MANAGER = "lazy.nvim"
THEME = "tokyonight"

[packages.nvim.variables.lsp]
enabled = true
servers = ["rust-analyzer", "pyright", "tsserver"]
```

**Key Features:**
- Scoped to a specific package only
- Override config variables for that package
- Support nested tables and arrays like config variables
- Perfect for package-specific configuration
- Available in templates and actions for that package

**Use Cases:**
- Different themes for different applications
- Package-specific paths or settings
- Feature flags per package
- Tool-specific configuration that varies by package

#### Variable Precedence

When the same variable is defined in multiple places:

```
User Variables (.uservariables.toml)  [Highest]
    ↓
Profile Variables (config.toml)
    ↓
Package Variables (config.toml)
    ↓
Config Variables (config.toml)
    ↓
Environment Variables                [Lowest]
```

### Packages

Packages represent individual dotfiles or directories. Each package has a unique name and defines where files are stored in your repository (`src`) and where they should be deployed (`dest`).

#### Package Structure

```toml
[packages.package_name]
src = "dotfiles/package_name"    # Path in repository
dest = "~/path/to/destination"    # Deployment destination
skip = false                      # Optional: skip unless in profile or explicit
dependencies = ["other_package"]  # Optional dependencies
pre_actions = ["command1"]        # Optional pre-deployment actions
post_actions = ["command2"]       # Optional post-deployment actions

[packages.package_name.variables] # Optional package-specific variables
VAR_NAME = "value"

[packages.package_name.targets]   # Optional profile-specific destinations
profile_name = "~/alt/path"
```

#### Package Naming Convention

DotR automatically generates package names based on the file or directory you import:

- **Files** are prefixed with `f_`
  - Example: `.bashrc` → `f_bashrc`
  - Example: `.vimrc` → `f_vimrc`
  
- **Directories** are prefixed with `d_`
  - Example: `nvim/` → `d_nvim`
  - Example: `tmux/` → `d_tmux`

Special characters (`.`, `-`) are replaced with underscores (`_`).

#### Package Properties

- **`src`** (required): Relative path in your dotfiles repository where the configuration is stored
- **`dest`** (required): Absolute or tilde-expanded path where the configuration should be deployed
- **`skip`** (optional): If `true`, package is only deployed when explicitly specified or via profile dependencies (default: `false`)
- **`dependencies`** (optional): Array of package names that this package depends on
- **`pre_actions`** (optional): Array of shell commands to run before deploying the package
- **`post_actions`** (optional): Array of shell commands to run after deploying the package
- **`variables`** (optional): Table of package-specific variables
- **`targets`** (optional): Table mapping profile names to alternative deployment destinations

#### Dependencies

Dependencies ensure that related packages are deployed together. When you deploy a package with dependencies, DotR automatically includes all dependent packages.

```toml
[packages.f_bashrc]
src = "dotfiles/f_bashrc"
dest = "~/.bashrc"
dependencies = ["f_bash_aliases", "f_bash_functions"]
```

### Profiles

Profiles enable environment-specific configurations, allowing you to have different settings for work, home, servers, or any other environment.

```toml
[profiles.work]
dependencies = ["f_bashrc", "d_nvim", "f_gitconfig"]

[profiles.work.variables]
GIT_EMAIL = "work@company.com"
THEME = "professional"

[profiles.home]
dependencies = ["f_bashrc", "d_nvim", "d_gaming"]

[profiles.home.variables]
GIT_EMAIL = "personal@email.com"
THEME = "colorful"
```

**Profile Properties:**
- **`dependencies`**: Array of package names to deploy when using this profile
- **`variables`**: Profile-specific variables that override package and config variables

See the [Profiles](Profiles) page for detailed documentation.

## Example Configuration

Here's a complete example showing common dotfile configurations:

```toml
banner = true

[variables]
EDITOR = "nvim"
SHELL = "/bin/zsh"
TERMINAL = "alacritty"

# Shell configurations
[packages.f_bashrc]
src = "dotfiles/f_bashrc"
dest = "~/.bashrc"

[packages.f_zshrc]
src = "dotfiles/f_zshrc"
dest = "~/.zshrc"

[packages.f_bash_aliases]
src = "dotfiles/f_bash_aliases"
dest = "~/.bash_aliases"

# Editor configurations
[packages.d_nvim]
src = "dotfiles/d_nvim"
dest = "~/.config/nvim"
dependencies = ["f_vimrc"]

[packages.f_vimrc]
src = "dotfiles/f_vimrc"
dest = "~/.vimrc"

# Git configuration
[packages.f_gitconfig]
src = "dotfiles/f_gitconfig"
dest = "~/.gitconfig"

# Terminal configurations
[packages.d_tmux]
src = "dotfiles/d_tmux"
dest = "~/.config/tmux"
post_actions = ["tmux source-file ~/.config/tmux/tmux.conf"]

[packages.d_alacritty]
src = "dotfiles/d_alacritty"
dest = "~/.config/alacritty"

# Neovim with package variables
[packages.d_nvim]
src = "dotfiles/d_nvim"
dest = "~/.config/nvim"
dependencies = ["f_vimrc"]
post_actions = [
    "echo 'Installing {{ PLUGIN_MANAGER }}...'",
    "nvim --headless +PluginInstall +qall"
]

[packages.d_nvim.variables]
PLUGIN_MANAGER = "lazy.nvim"
THEME = "tokyonight"
```

## Working with Configuration

### Viewing Variables

To see all available variables (including environment variables and complex structures):

```bash
dotr print-vars
```

This displays all variables with proper formatting for nested structures:

```
User Variables:
  EDITOR = vim
  HOME = /Users/username
  git =
    name = John Doe
    email = john@example.com
  favorite_langs = [
    - Rust
    - Python
    - JavaScript
  ]
```

### Manual Configuration Editing

You can manually edit `config.toml` to:

- Add or modify variables
- Update package paths
- Add dependencies between packages
- Change deployment destinations

After making manual changes, ensure your TOML syntax is valid. DotR will validate the configuration on the next command.

### Path Resolution

DotR supports multiple path formats:

- **Tilde expansion**: `~/.config/nvim` expands to your home directory
- **Absolute paths**: `/etc/config`
- **Relative paths**: `src/config` (resolved from working directory)

## Repository Structure

When you initialize a DotR repository, the following structure is created:

```
.
├── config.toml          # Main configuration file
├── .gitignore          # Ignores .uservariables.toml
├── .uservariables.toml # User-specific variables (not tracked)
└── dotfiles/           # Your dotfiles are stored here
    ├── f_bashrc
    ├── f_zshrc
    ├── d_nvim/
    │   ├── init.lua
    │   └── lua/
    └── d_tmux/
        ├── tmux.conf
        └── theme.conf
```

## Best Practices

1. **Use config variables** for settings shared across machines (themes, default editors)
2. **Use package variables** for package-specific settings (plugin managers, themes per app)
3. **Use profile variables** for environment-specific settings (work vs home emails, paths)
4. **Use user variables** for machine-specific or sensitive data (API keys, local paths)
5. **Set up dependencies** for related configurations (shell configs, editor plugins)
6. **Use actions** for post-deployment setup (installing plugins, reloading services)
7. **Use profiles** to organize configurations for different environments
8. **Never commit** `.uservariables.toml` to version control
9. **Use descriptive names** when manually creating packages
10. **Document user variables** in your README so you know what to set up on new machines

## Backup Files

When deploying dotfiles, DotR automatically creates backups with the `.dotrbak` extension:

- Files: `~/.bashrc` → `~/.bashrc.dotrbak`
- Directories (granular): Individual files within directories get `.dotrbak` extensions (e.g., `init.lua.dotrbak`)

**Granular Changes (v0.13.0+):**
- Only files with actual content changes are deployed and backed up
- Unchanged files are skipped, making deployments faster and avoiding unnecessary backup clutter
- Use the `diff` command to preview exactly what will change before deploying

This ensures you can always restore your previous configuration if needed.
