# Repository Guidelines & CI/CD Standards

## CI/CD and GitHub Actions Resource Management

To maintain lean, predictable CI/CD execution and prevent wasted compute on multiplatform builds:

1. **Selective Packaging & Matrix Execution**:
   - Do NOT run heavy cross-platform packaging matrices (Windows, macOS, Ubuntu) on ordinary branch pushes or documentation changes.
   - Pushes to `main` and Pull Requests run a fast validation job (`check`) on `ubuntu-latest` to verify frontend compilation.
   - Full multi-OS Electron packaging and artifact uploading runs strictly on release tags (`v*`) or intentional `workflow_dispatch` invocations.

2. **Concurrency & Safe Releases**:
   - Concurrency is configured with `cancel-in-progress: true` for branch pushes so outdated commits cancel automatically.
   - Release tags (`v*`) are protected from cancellation (`cancel-in-progress: false`) to ensure safe, atomic release deployments.

3. **Path Filtering**:
   - Documentation (`docs/**`, `*.md`), asset attachments (`attached_assets/**`), and repository meta files are ignored from triggering builds.

4. **Artifact Management**:
   - Intermediate packaging artifacts expire after 7 days (`retention-days: 7`) since release binaries are permanently stored in GitHub Releases.
