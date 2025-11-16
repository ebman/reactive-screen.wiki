# Reactive Multi-Monitor Light Show

Welcome to the comprehensive documentation for the Reactive Multi-Monitor Light Show!

## About This Project

An immersive, audio-reactive visualization system that transforms your multi-monitor setup into a stunning light show. Features organic fractals, glowing orbs, atmospheric fog effects, and real-time audio synchronization.

**Key Features:**
- Real-time audio reactivity with FFT analysis
- Flexible multi-monitor spanning (auto-detects any number of monitors)
- Three unique visual styles (Regular, Smokey, Fluffy)
- 60 FPS performance with hardware acceleration
- Automated security scanning and safe dependencies
- Cross-distribution support (Ubuntu, Fedora, Arch, openSUSE, etc.)

---

## Getting Started

### New Users
1. **[Installation Guide](Installation-Guide)** - Complete setup instructions for all Linux distributions
2. **[Quick Start](Quick-Start)** - Get your light show running in 5 minutes
3. **[FAQ](FAQ)** - Common questions and troubleshooting

### Configuration
- **[Monitor Configuration](Monitor-Configuration)** - Auto-detect or manually configure your displays

---

## Documentation

### Visual Styles

**Regular Version** - Clean, vibrant fractals with glowing orbs
- Kaleidoscope spirals with 8-way symmetry
- Organic fractal tendrils
- Floating glowing orbs
- Pulsing energy rings
- Best performance

**Smokey Version** - Atmospheric fog and dreamy effects
- Everything from Regular PLUS
- 500 atmospheric fog particles
- 12-layer gradient rendering
- Ultra-smooth blending
- Higher GPU/CPU usage

**Fluffy Version** - Ultra-smooth, cloud-like visuals
- All Regular effects with 3x thicker lines
- No harsh edges anywhere
- Multi-layer particle glow
- Cloud-like soft rendering
- Similar performance to Regular

### Reference Documentation

- **[Visual Effects Reference](Visual-Effects-Reference)** - Complete technical reference of all visual effects
- **[FAQ](FAQ)** - Frequently asked questions with detailed solutions

---

## Quick Links

### Repository
- [Main Repository](https://github.com/ebman/reactive-screen) - Source code and releases
- [Security Policy](https://github.com/ebman/reactive-screen/blob/master/SECURITY.md) - Security practices and reporting
- [README](https://github.com/ebman/reactive-screen/blob/master/README.md) - Project overview

### Community
- [Issue Tracker](https://github.com/ebman/reactive-screen/issues) - Report bugs or request features
- [Discussions](https://github.com/ebman/reactive-screen/discussions) - Ask questions and share ideas

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **OS** | Linux with X11 (Ubuntu, Fedora, Arch, openSUSE, etc.) |
| **Display** | Any number of monitors (auto-detected) |
| **Audio** | Microphone input |
| **Python** | 3.8 or higher |
| **RAM** | 2GB minimum, 4GB recommended |
| **GPU** | Any with OpenGL support |

**Note:** Wayland is not supported - use X11 session instead.

---

## Need Help?

1. **Check the [FAQ](FAQ)** - Most common issues are answered here
2. **Search [existing issues](https://github.com/ebman/reactive-screen/issues)**
3. **[Create a new issue](https://github.com/ebman/reactive-screen/issues/new)** if you can't find a solution

---

## Security

This project uses automated security scanning:
- **Bandit** - Python security linter
- **Safety** - Dependency vulnerability scanner
- **CodeQL** - GitHub's semantic code analysis
- **ShellCheck** - Bash script security

All scans run automatically on every commit. View the [Security Policy](https://github.com/ebman/reactive-screen/blob/master/SECURITY.md) for details.

---

**Last Updated:** 2025-11-16
