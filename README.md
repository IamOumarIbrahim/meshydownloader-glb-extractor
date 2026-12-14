<div align="center">

# MeshyDownloader

**Extracts and downloads decrypted GLB 3D models directly from public Meshy.ai share links.**

![Platform](https://img.shields.io/badge/Platform-Windows-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-CC0--1.0-black)
![Dependency](https://img.shields.io/badge/Dependency-websockets%2011.0%2B-black)

<img src="assets/demo.gif" alt="MeshyDownloader live demo" width="800">

</div>

## What it does

- **Worker interception:** Hooks into browser Web Workers through the Chrome DevTools Protocol (CDP) to capture decrypted 3D data from memory.
- **Clean asset export:** Saves complete GL Transmission Format (GLB) files to your local drive without manual network inspection.
- **Anti-detection automation:** Runs an off-screen browser session to avoid bot blocks and keep render loops active during decryption.
- **Desktop interface:** Provides a graphical user interface (GUI) with real-time logs, URL input, and folder selection.

## Quick start

```bash
git clone https://github.com/IamOumarIbrahim/meshydownloader-glb-extractor.git
cd meshydownloader-glb-extractor
pip install websockets
python meshy_downloader.py
```

## Usage

The application requires a valid public link and a destination folder to run extraction.

| Control | Purpose | Default |
|---|---|---|
| Meshy.ai Model URL | Public share link from Meshy.ai | `https://www.meshy.ai/s/...` |
| Save Directory | Target output folder for decrypted `.glb` files | Current working directory |
| Extract & Download Model | Starts the extraction process and saves the file | n/a |

<details>
<summary>System requirements and troubleshooting</summary>

### System requirements

- **Operating System:** Windows 10 or Windows 11.
- **Browser:** Google Chrome or Microsoft Edge installed on the default system path.
- **Python:** Python 3.10 or higher with the `websockets` package.

### How it works

1. The script finds a local installation of Google Chrome or Microsoft Edge.
2. It launches an isolated browser session with remote debugging enabled on a dynamic port.
3. It navigates to the public share link and injects worker interception scripts.
4. When Meshy.ai finishes decrypting the asset, the worker catches the memory buffer and writes the `.glb` file to disk.

### Debug captures

If a page fails to load or encounters a paywall, the tool saves a screenshot and full HTML document to the `_debug/` folder inside your save directory.

### Prebuilt binaries

Windows users who prefer not to install Python can run `MeshyDownloader.exe` directly or install it using `MeshyDownloader_setup.exe`.

</details>

## License

Released into the public domain under the [CC0 1.0 Universal License](LICENSE).
