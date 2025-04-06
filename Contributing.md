Thanks for your interest in contributing! StationeersServerUI is a passion project that’s grown from a niche tool into something with big potential. Whether you’re a coder, designer, or just have ideas, there’s a place for you.

## Project Background & Current Status

StationeersServerUI began as my seccond go project and has grown into something with significant potential. However, the reality is that maintaining and expanding this project alone has become increasingly challenging while I write new code and features. Just recently in V4, I ripped out probably 60% of the Code and rewrote it.

The project is at a juncture - with proper collaborative development, it could evolve into the envisioned RetroCmd platform that serves a much broader gaming community. Without additional contributors, progress will inevitably be slower and more limited in scope.

If you're interested in joining a project with real-world utility, visible impact, and exciting technical challenges, this is an excellent opportunity to make a difference. Even a few hours of your time could significantly move this project forward.

### 🔴 UI Development Help Needed! 🔴

**I urgently need UI/UX developers!** The current interface _works_ but is cobbled together with my minimal JavaScript and HTML skills plus some AI-generated CSS. While it looks _actually_ decent, the functionality and user experience could be vastly improved by someone with proper frontend development expertise.

If you have experience with:
- Modern JavaScript frameworks (React, Vue, etc.)
- Responsive design
- User experience design
- Frontend optimization
- API Based Frontends

Please consider contributing! The project would benefit enormously from a thoughtful UI redesign that maintains the retro aesthetic while improving usability and performance.

## Future Vision: RetroCmd

<div style="text-align: center;">
  <img src="https://github.com/user-attachments/assets/bfbb47c4-9cb2-4cff-a18f-81962f9e9ca9" width="300" height="auto" alt="RetroCmd">

  What’s next? Picture this: a sleek, retro-styled tool that manages *any* SteamCMD-based game server—not just Stationeers. Think real-time control, Discord integration, and a setup so smooth it doesn’t make you want to pull your hair out. I`m calling it **RetroCmd** (working title!), and it’s on the horizon—maybe a year out while life stuff settles. Want to help shape it? Jump in now—StationeersServerUI is the foundation, and RetroCmd will build on it. Ideas, code, or feedback welcome!
</div>

Let’s make server management suck less, together!

## Official Repository

This project's home is at https://github.com/JacksonTheMaster/StationeersServerUI.

While forks are welcome for testing, please contribute back to the main repository.

## Branching Strategy

We use the following branch structure to maintain code quality:

- **`main`**: Stable, production-ready code. Merges here are polished and tested.
- **`nightly`**: The bleeding-edge development branch—mostly stable, but still a work in progress.
- **Feature branches**: Spin off from `nightly` for specific feature work. Name them like `add-cool-thing`, e.g., `add-linux-vine`. Keep them short-lived.
- **Fix branches**: Spin off from the branch with the issue for your work. Name it like `fix-important-thing`, e.g., `fix-steamcmd-installer`. Keep them short-lived and possibly tied to an issue or PR.

## Versioning

We follow [semantic versioning](https://semver.org/) in spirit—`MAJOR.MINOR.PATCH`—but the process is automated via `build.go`:

- **`MAJOR`**: Bumped _manually_ for big, incompatible changes or major milestones.
- **`MINOR`**: Incremented _manually_ for backwards-compatible features.
- **`PATCH`**: _Auto-incremented on each build_ by `build.go` for bug fixes and small tweaks.

The script updates `src/config/config.go`, builds the executable, and cleans up old builds. No need to mess with versions yourself—focus on the code, and the build handles the rest!

## How You Can Help

1. **Report Issues**
   - Open an issue on GitHub for bugs or feature requests
   - Provide detailed information to help reproduce the issue

2. **Submit Pull Requests**
   - Fork the repository
   - Create a new branch from `nightly` for your changes
   - Make your changes and test them thoroughly
   - Submit a pull request with a clear description of your changes

3. **Improve Documentation**
   - Help improve this wiki
   - Create tutorials or guides for specific use cases
   - Report unclear or outdated documentation

4. **Testing**
   - Test new features and report any issues
   - Verify bug fixes work as expected
   - Test on different platforms and configurations

## Development Environment Setup

1. Install Go 1.22.1 or later
2. Clone the repository
3. Run `go mod download` to install dependencies
4. Use `go run build.go` to build the application

## Code Style Guidelines

- Follow standard Go coding conventions
- Write clear, concise comments
- NEEDED: write tests!

## Next Steps

- [Acknowledgments](Acknowledgments) - View project contributors and acknowledgments
