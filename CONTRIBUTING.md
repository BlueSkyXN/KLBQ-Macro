# Contributing to KLBQ-Macro

Thank you for your interest in contributing to KLBQ-Macro! This document provides guidelines for contributing to the project.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [How to Contribute](#how-to-contribute)
3. [Development Setup](#development-setup)
4. [Contribution Guidelines](#contribution-guidelines)
5. [File Naming Conventions](#file-naming-conventions)
6. [Documentation Standards](#documentation-standards)
7. [Pull Request Process](#pull-request-process)

## Code of Conduct

This project follows a simple code of conduct:

- Be respectful and constructive
- Focus on what is best for the community
- Show empathy towards other community members
- Provide helpful feedback
- Accept constructive criticism gracefully

## How to Contribute

### Types of Contributions Welcome

1. **New Weapon Configurations**
   - Add missing weapon profiles
   - Optimize existing configurations
   - Season-specific adjustments

2. **Documentation Improvements**
   - Fix typos and errors
   - Add clarifications
   - Translate to other languages
   - Add examples and tutorials

3. **Bug Fixes**
   - Fix configuration errors
   - Correct documentation issues
   - Resolve profile problems

4. **Feature Enhancements**
   - New macro functionality
   - Improved user experience
   - Better organization

### What NOT to Contribute

- Malicious code or configurations
- Copyrighted material without permission
- Spam or irrelevant content
- Personal information or credentials
- Configurations for cheating or exploiting games

## Development Setup

### Prerequisites

1. **Git**
   ```bash
   git --version
   ```

2. **Text Editor**
   - VS Code (recommended)
   - Notepad++
   - Any text editor with Lua support

3. **Logitech G-Hub** (for testing)
   - Latest version recommended
   - Logitech gaming mouse required

### Setting Up Development Environment

1. **Fork the Repository**
   - Click "Fork" button on GitHub
   - Clone your fork locally

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/KLBQ-Macro.git
   cd KLBQ-Macro
   ```

3. **Add Upstream Remote**
   ```bash
   git remote add upstream https://github.com/BlueSkyXN/KLBQ-Macro.git
   ```

4. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Contribution Guidelines

### Adding New Weapon Configuration

1. **Edit config/weapons.lua**
   ```lua
   -- Add weapon configuration
   NewWeaponNumber = 5  -- Recoil compensation value
   
   -- Add G-key binding (optional)
   NewWeapon_Gkey = 0  -- G-key number or 0 to disable
   
   -- Add secondary configuration (optional)
   NewWeaponkey = 4    -- Secondary recoil value
   ```

2. **Document in WEAPONS.md**
   ```markdown
   #### New Weapon (Operator)
   ```lua
   NewWeaponNumber = 5
   NewWeapon_Gkey = 10
   ```
   - **Type:** Weapon category
   - **Recoil:** Recoil pattern description
   - **Recommended:** 4-6
   - **Notes:** Any special considerations
   ```

3. **Test Configuration**
   - Import profile to G-Hub
   - Test in Training Grounds
   - Verify at multiple ranges
   - Document test results

### Modifying Existing Configuration

1. **Document Change Reason**
   - Why is the change needed?
   - What problem does it solve?
   - How was it tested?

2. **Test Thoroughly**
   - Test original configuration
   - Test modified configuration
   - Compare results
   - Document improvements

3. **Update Documentation**
   - Update WEAPONS.md if values change
   - Update CHANGELOG.md
   - Note any breaking changes

## File Naming Conventions

### Profile Files (XML)

Format: `product-type-qualifier-date.xml`

Examples:
- `klbq-standard.xml` - Base profile
- `r6-siege-y9s2-2024-06-15.xml` - Seasonal profile
- `klbq-legacy-2023-06.xml` - Archived profile

Rules:
- Use lowercase
- Use hyphens for separation
- Use ISO date format (YYYY-MM-DD)
- Be descriptive but concise

### Configuration Files (Lua)

Format: `category.lua`

Examples:
- `weapons.lua` - Weapon configurations
- `characters.lua` - Character-specific settings
- `advanced.lua` - Advanced options

Rules:
- Use lowercase
- Single word preferred
- Use underscores if multi-word needed
- Clear, self-documenting names

### Documentation Files (Markdown)

Format: `FILENAME.md` or `FILENAME_LANG.md`

Examples:
- `README.md` - Main documentation
- `README_CN.md` - Chinese translation
- `SETUP.md` - Setup guide
- `WEAPONS.md` - Weapon reference

Rules:
- Use UPPERCASE for main docs
- Use underscore for language codes
- Be descriptive
- Follow existing patterns

## Documentation Standards

### Markdown Format

1. **Headers**
   ```markdown
   # Main Title (H1)
   ## Section (H2)
   ### Subsection (H3)
   ```

2. **Code Blocks**
   ````markdown
   ```lua
   -- Lua code example
   WeaponNumber = 5
   ```
   ````

3. **Lists**
   ```markdown
   - Unordered item
   - Another item
   
   1. Ordered item
   2. Another item
   ```

4. **Links**
   ```markdown
   [Link Text](./path/to/file.md)
   ```

### Documentation Requirements

For new features:
- Update README.md if user-facing
- Add to SETUP.md if setup-related
- Document in WEAPONS.md if weapon-specific
- Add to CHANGELOG.md

For translations:
- Maintain same structure as English version
- Keep technical terms consistent
- Use appropriate cultural examples
- Test all links

## Pull Request Process

### Before Submitting

1. **Update Your Fork**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Test Changes**
   - Import profiles to G-Hub
   - Test all modified configurations
   - Verify documentation renders correctly
   - Check for broken links

3. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add configuration for new weapon"
   ```

### Commit Message Format

Follow conventional commits:

```
type(scope): brief description

Detailed description if needed

Fixes #issue_number
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code restructuring
- `test`: Test additions
- `chore`: Maintenance tasks

Examples:
```
feat(weapons): add MP7 configuration
fix(config): correct AK47 recoil value
docs(setup): add troubleshooting section
refactor(structure): reorganize profile files
```

### Creating Pull Request

1. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open Pull Request**
   - Go to GitHub repository
   - Click "New Pull Request"
   - Select your fork and branch
   - Fill in the template

3. **Pull Request Template**
   ```markdown
   ## Description
   Brief description of changes
   
   ## Type of Change
   - [ ] New feature
   - [ ] Bug fix
   - [ ] Documentation update
   - [ ] Configuration change
   
   ## Testing
   Describe how you tested the changes
   
   ## Checklist
   - [ ] Code follows style guidelines
   - [ ] Documentation updated
   - [ ] Changes tested in-game
   - [ ] CHANGELOG.md updated
   ```

### Review Process

1. **Automated Checks**
   - File naming validation
   - Documentation linting
   - Link checking

2. **Manual Review**
   - Code quality
   - Documentation accuracy
   - Testing thoroughness

3. **Feedback**
   - Address reviewer comments
   - Make requested changes
   - Update as needed

4. **Approval and Merge**
   - Approved by maintainer
   - Merged to main branch
   - Credit given in CHANGELOG

## Questions?

- **General Questions**: [GitHub Discussions](https://github.com/BlueSkyXN/KLBQ-Macro/discussions)
- **Bug Reports**: [GitHub Issues](https://github.com/BlueSkyXN/KLBQ-Macro/issues)
- **Feature Requests**: [GitHub Issues](https://github.com/BlueSkyXN/KLBQ-Macro/issues)

## License

By contributing, you agree that your contributions will be licensed under the GPL-3.0 License.

---

Thank you for contributing to KLBQ-Macro! 🎮
