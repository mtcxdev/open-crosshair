# Repository Guidelines & CI/CD Standards

## Public Repository CI/CD Management

This is a public open-source desktop application. Standard GitHub-hosted runners (Ubuntu, Windows, macOS) are included without per-minute billing fees.

1. **Cross-Platform Compatibility**:
   - Platform validation across Windows, Linux, and macOS must be preserved on `main` and Pull Requests to catch operating system and native Electron build breakages early.
   - Use supported Node.js LTS (Node 22).

2. **Release Artifact Management**:
   - Binary artifacts are uploaded only during release events (tags `v*` or explicit manual dispatch) to prevent unnecessary artifact storage buildup.
   - Final release assets are permanently distributed via GitHub Releases.

3. **Concurrency Control**:
   - Concurrency is configured with `cancel-in-progress: true` for branch pushes so outdated commits cancel automatically.
   - Release tags (`v*`) are protected from cancellation (`cancel-in-progress: false`) to ensure safe, atomic release deployments.

4. **Path Filtering**:
   - Non-runtime documentation (`README.md`, `LICENSE`, `.gitignore`) is excluded from triggering builds. Never blanket-exclude `.github/**` or application assets.
