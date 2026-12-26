# dev-setup
Comprehensive Development Environment Setup Script

**Repository:** [ProSuicide/dev-setup](https://github.com/ProSuicide/dev-setup)
**Author:** Joy Felix Sidabutar
**License:** MIT

## 📋 Overview
`dev-setup` is a bash script for comprehensive development environment setup. Supports multiple languages, tools, and IDE configuration in a single command.

## 🚀 Supported Languages & Tools
- **Java** (versions 17, 21, etc.)
- **Node.js** (latest LTS)
- **Python** (3.11+)
- **Rust** (with clippy, rustfmt)
- **Go** (1.22+)
- **Docker** and Docker Compose
- **Git** configuration
- **IDE Setup** (VS Code, Neovim)
- **All** (installs everything above)

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/ProSuicide/dev-setup.git

# Enter the directory
cd dev-setup

# Make the script executable
chmod +x dev-setup

# Optionally copy to PATH
cp dev-setup ~/.local/bin/
chmod +x ~/.local/bin/dev-setup
```

## � Usage

### Basic Commands

```bash
# Set up Java 17
dev-setup java 17

# Set up Node.js latest
dev-setup node latest

# Set up Python
dev-setup python 3.11

# Set up Rust with components
dev-setup rust

# Set up Go
dev-setup go 1.22

# Set up Docker
dev-setup docker

# Set up Git configuration
dev-setup git

# Set up VS Code IDE
dev-setup vscode

# Set up Neovim IDE
dev-setup neovim

# Install everything
dev-setup all
```

### Version Arguments
You can specify versions as the second argument:
- `dev-setup java 11` - Java 11
- `dev-setup node 20` - Node.js 20
- `dev-setup python 3.12` - Python 3.12

## 📦 Features

| Feature | Description |
|---------|-------------|
| **Multi-language** | Supports Java, Node.js, Python, Rust, Go |
| **Package Manager** | Auto-detects and uses apt, yum, dnf, pacman, or brew |
| **IDE Setup** | VS Code and Neovim configuration |
| **Component Management** | clippy, rustfmt, and other language-specific tools |
| **Service Setup** | Docker, system services |
| **Global Packages** | npm, pip, cargo, go installations |
| **Cross-platform** | Linux (Debian/Ubuntu/RHEL/Mac) |

## 🛡️ Supported Package Managers
- **apt** (Debian/Ubuntu)
- **yum** (RHEL/CentOS)
- **dnf** (Fedora)
- **pacman** (Arch)
- **brew** (macOS)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit Pull Requests.

1. Fork the project
2. Create your feature branch (`git checkout -b fitur-baru`)
3. Commit your changes (`git commit -m 'Menambahkan fitur baru'`)
4. Push to the branch (`git push origin fitur-baru`)
5. Create a Pull Request

## 📞 Contact

- **Author:** Joy Felix Sidabutar
- **GitHub:** [@ProSuicide](https://github.com/ProSuicide)
- **Repository:** [dev-setup](https://github.com/ProSuicide/dev-setup)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Last Updated:** 2026-12-26