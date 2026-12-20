# FileScope

Inspect files locally in your browser: metadata, SHA-256 checksums, image dimensions, and text previews.

**[Open FileScope](https://renner-prox.github.io/filescope-inspector/)**

## Features
- Drag and drop or browse multiple files
- File size, MIME type, extension, and modification date
- SHA-256 checksum using the Web Crypto API
- Image preview and intrinsic dimensions
- Safe text preview for common text and source formats (first 64 KB)
- Download the original file and copy its checksum
- Responsive layout; no dependencies or server uploads

## Run locally
Open `index.html` or use `python3 -m http.server 8000`. SHA-256 requires a secure context (HTTPS or localhost) in modern browsers.

## Privacy
Files are read only in your browser. No content is transmitted. Large files are read into memory when calculating SHA-256; keep that in mind for very large files.

## License
MIT.
