# Extractor Mining Pro

A professional-grade reverse engineering tool for game assets and archives. Features extraction, analysis, and conversion of game resources.

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![GUI](https://img.shields.io/badge/GUI-CustomTkinter-orange)

## 🎮 Features

### Core Tools
- **Archive Browser** - Browse ZIP, PAK, RAR, 7z, BSA archives
- **File Extraction** - Extract individual files or batch extract all
- **Hex Viewer** - View file contents in hexadecimal
- **String Extractor** - Find printable strings in binary files
- **Entropy Analyzer** - Detect encryption/compression

### Advanced Tools
- **NVIGI AI Engine** - Heuristic analysis and classification
- **HyperRipper** - Scan binary files for embedded assets
- **CDM Decryptor** - Basic decryption tools (XOR, Zlib)
- **Texture Optimizer** - Optimize images for PBR workflows
- **USD Mesh Ripper** - Export mesh data to OBJ/STL formats
- **Batch Rename** - Rename multiple files with rules
- **Export Reports** - Generate JSON/CSV/TXT reports

### RTX & Remaster Tools
- RTX Remix Compatibility Scanner
- Ray Tracing Preview (UI)
- DLSS Upscaler (UI)
- ReLighting Tool (UI)
- MDL Editor (Template-based)

## 📸 Screenshots

```
┌─────────────────────────────────────────────────────────────┐
│ EXTRACTOR MINING PRO                                        │
├─────────────────────────────────────────────────────────────┤
│ [Open Archive] [Add Asset] [Extract All] [Settings]        │
├────────────┬─────────────────────────────┬────────────────┤
│ TOOLS     │  Explorer    Reading  Visual │ METADATA       │
│ ──────────│  ─────────────────────────── │ ──────────────│
│ HyperRipper│ file1.png  file2.dat     │ File: xxx      │
│ Hex Reader │ file3.ogg  file4.dds     │ Size: xxx KB   │
│ NVIGI AI   │ ...                       │ Entropy: x.x   │
│            │                            │                 │
│ RTX TOOLS  │                            │ [Extract]      │
│ ──────────│                            │                │
│ USD Ripper │                            │                │
│ MDL Editor │                            │                │
│ DLSS       │                            │                │
└────────────┴─────────────────────────────┴────────────────┘
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/extractor-mining.git
cd extractor-mining

# Install dependencies
pip install -r requirements.txt

# Run the application
python src/main.py
```

## 📦 Requirements

```
customtkinter
CTkMessagebox
darkdetect
pillow
```

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+O | Open Archive |
| Ctrl+E | Extract Selected |
| Ctrl+A | Extract All |
| Ctrl+F | Focus Search |
| Ctrl+H | Hex Viewer |
| Ctrl+N | NVIGI Analysis |
| Escape | Clear Selection |

## ⚠️ Limitations

Some advanced features are UI-only and require external tools:
- Ray Tracing, DLSS, Remasterization require NVIDIA RTX SDK
- USD/GLTF export is basic - may need manual adjustment
- RAR/7z support requires additional Python modules

## 📝 License

MIT License - See LICENSE file for details.

## 👤 Author

Your Name - [GitHub](https://github.com/yourusername)

## 🤝 Contributing

Contributions welcome! Please feel free to submit a Pull Request.
