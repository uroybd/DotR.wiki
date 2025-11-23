# Diff Command

The `diff` command shows you what changes would be made if you deployed your dotfiles, without actually modifying any files. This is useful for previewing changes, debugging templates, and verifying configurations before deployment.

## Overview

The diff command provides a line-by-line comparison between:
- Files in your repository (with templates compiled)
- Files currently deployed on your system

This allows you to:
- **Preview changes** before deploying to a new machine
- **Check what you've modified** locally before updating back to your repository
- **Debug templating** issues by seeing the compiled output
- **Verify profile-specific** configurations

## Basic Usage

```bash
# Show differences for all packages
dotr diff

# Show differences for specific packages
dotr diff --packages bashrc,nvim

# Show differences with profile variables applied
dotr diff --profile work

# Combine package and profile filters
dotr diff --packages nvim,tmux --profile home

# Continue even if some packages fail
dotr diff --ignore-errors
```

## Output Format

The diff command shows a **line-by-line comparison** with color coding:

- **Lines starting with `-`** (in red): Lines that exist in the deployed file but not in the repository
- **Lines starting with `+`** (in green): Lines that exist in the repository but not in the deployed file
- **Lines starting with a space**: Unchanged lines (for context)

### Example Output

```diff
[INFO] Diff for package 'f_bashrc':
[INFO] Differences for 'dotfiles/f_bashrc' at '/home/user/.bashrc':
 # Bashrc configuration
-export EDITOR=vim
+export EDITOR=nvim
 export PATH="$HOME/.local/bin:$PATH"
+alias ll='ls -la'
```

In this example:
- The deployed file has `EDITOR=vim` (shown with `-`)
- The repository has `EDITOR=nvim` (shown with `+`)
- A new alias has been added to the repository (shown with `+`)

## Command Options

```bash
dotr diff [OPTIONS]

Options:
  -p, --packages <PACKAGES>    Comma-separated list of packages to diff
  -P, --profile <PROFILE>      Use profile-specific variables and targets
  --ignore-errors              Continue diffing remaining packages even if errors occur
  -w, --working-dir <DIR>      Specify working directory
  -h, --help                   Print help
```

The `--ignore-errors` flag is particularly useful when diffing multiple packages where some may have issues (missing files, permission errors, etc.) but you still want to see the diff for the remaining packages.

## Use Cases

### 1. Preview Changes Before Deployment

Check what will change on a new machine before running deploy:

```bash
# See all changes
dotr diff

# Review changes, then deploy if satisfied
dotr deploy
```

### 2. Verify Template Compilation

Debug templating issues by seeing the compiled output:

```bash
# Check how templates render with current variables
dotr diff --packages nvim

# Check how templates render with profile variables
dotr diff --packages nvim --profile work
```

### 3. Profile-Specific Configuration Testing

Verify that different profiles produce the expected configurations:

```bash
# Check work profile configuration
dotr diff --profile work

# Compare with home profile
dotr diff --profile home
```

### 4. Check Local Modifications

See what you've changed locally before updating back to repository:

```bash
# See what's different in your deployed files
dotr diff

# If you want to keep the changes, update them
dotr update
```

### 5. Selective Package Verification

Check specific packages without showing all diffs:

```bash
# Only check git and bash configurations
dotr diff --packages f_gitconfig,f_bashrc

# Check editor configurations
dotr diff --packages d_nvim,f_vimrc
```

## How Diff Works

1. **Loads configuration** from `config.toml`
2. **Applies profile variables** if `--profile` is specified
3. **Compiles templates** using Tera with all available variables
4. **Respects ignore patterns** - files matching ignore patterns are excluded
5. **Compares files** between repository and deployed locations
6. **Shows differences** in unified diff format

**Note:** Files that match ignore patterns in the package configuration are automatically excluded from the diff output.

### Template Handling

For templated files, diff shows the **compiled output**:

**Repository file (dotfiles/f_bashrc):**
```bash
export EDITOR="{{ EDITOR }}"
export THEME="{{ THEME }}"
```

**With variables:**
```toml
[variables]
EDITOR = "nvim"
THEME = "tokyonight"
```

**Diff output shows compiled result:**
```diff
+export EDITOR="nvim"
+export THEME="tokyonight"
```

## Granular Changes

DotR v0.13.0 introduced **granular copying and backups**, which work hand-in-hand with the diff command:

- **Only changed files are deployed** - if a file's content hasn't changed, it won't be copied
- **Per-file backups** - backups are created with `.dotrbak` extension (e.g., `init.lua.dotrbak`, `.bashrc.dotrbak`)
- **Efficient updates** - reduces unnecessary file operations and backup clutter

This means:
1. Running `diff` before `deploy` shows exactly what will be changed
2. Only files that actually differ will be deployed and backed up
3. Unchanged files are skipped entirely, making deployments faster

## Workflow Examples

### New Machine Setup

```bash
# Clone your dotfiles
git clone https://github.com/user/dotfiles.git ~/dotfiles
cd ~/dotfiles

# Preview what will be deployed
dotr diff

# Review changes, then deploy
dotr deploy
```

### Testing Configuration Changes

```bash
# Make changes to your repository
vim dotfiles/f_bashrc

# Preview the changes
dotr diff --packages f_bashrc

# Deploy if satisfied
dotr deploy --packages f_bashrc
```

### Profile Switching

```bash
# Check what would change with work profile
dotr diff --profile work

# Check what would change with home profile
dotr diff --profile home

# Deploy the one you want
dotr deploy --profile work
```

### Before Updating Repository

```bash
# Made changes to deployed files? Check what's different
dotr diff

# Update changed files back to repository
dotr update
```

## Combining with Other Commands

The diff command works seamlessly with other DotR commands:

```bash
# Preview changes, deploy, then check again
dotr diff
dotr deploy
dotr diff  # Should show no differences

# Check specific package with profile
dotr diff --packages nvim --profile work

# Deploy that same configuration
dotr deploy --packages nvim --profile work

# Update after local changes
dotr diff  # See what changed
dotr update  # Update repository
```

## Troubleshooting

### No Output

If `dotr diff` shows no output:
- Files in repository match deployed files exactly
- No packages are configured
- Package destinations don't exist yet (nothing to compare)

### Diff Shows Unexpected Changes

- Check that templates are compiling correctly: `dotr print-vars`
- Verify profile variables are what you expect: `dotr print-vars --profile name`
- Ensure destination paths in `config.toml` are correct

### Template Variables Not Rendering

- Make sure variables are defined (check with `dotr print-vars`)
- Check variable precedence: user > profile > package > config > environment
- Verify Tera syntax: `{{ VARIABLE }}` not `$VARIABLE`

### Permission Errors

- Ensure you have read access to deployed file locations
- Check that file paths are correct in `config.toml`

## Best Practices

1. **Always diff before deploy** on a new machine to see what will change
2. **Use diff after making changes** to verify your modifications
3. **Test profile configurations** with diff before switching environments
4. **Review template output** to ensure variables compile correctly
5. **Diff specific packages** when working on particular configurations
6. **Use with profiles** to test environment-specific setups
7. **Check before updating** to see what local changes you've made

## Further Reading

- [Configuration Guide](Configuration) - Learn about package configuration
- [Templating Guide](Templating) - Learn about variable usage in templates
- [Profiles Guide](Profiles) - Learn about environment-specific configurations
- [Home](Home) - Return to main documentation
