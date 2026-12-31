# NEXUS Client 0.4.2 — Rust preview

A native Windows desktop launcher shell built with Rust + egui. This is a UI prototype: it does **not** download, install, or launch Minecraft yet.

## Build locally

Install the stable Rust toolchain (Cargo included), then run:

```powershell
cargo run
```

To create an optimized Windows executable:

```powershell
cargo build --release
```

The executable is written to `target\release\nexus-client.exe`.

## Build on GitHub

1. Upload the contents of this folder to the root of a GitHub repository.
2. Make sure `.github/workflows/build.yml` is included.
3. Open the repository's **Actions** tab.
4. Select **Build NEXUS Client** and click **Run workflow**, or push a commit to `main`.
5. When the job succeeds, open the run and download `NEXUS-Client-Windows` under **Artifacts**.

The artifact is a ZIP containing `nexus-client.exe`.

## Notes

- Profiles and settings use eframe's local persistence feature.
- No Node.js, Electron, web server, or separate runtime is required.
- GitHub Actions downloads and compiles the Rust dependencies automatically.
- The project currently contains source code and build configuration, not a prebuilt EXE.
- Minecraft launching, mod downloads/installation, account authentication, and Java management are not implemented yet.
