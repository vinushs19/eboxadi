# USB Auto Typer Website

Static download website for the C++ Win32 `AutoTyper.exe` application.

## Files
- `index.html` — Landing page with direct download link to `./downloads/AutoTyper.exe`
- `downloads/AutoTyper.exe` — Standalone C++ Windows executable (statically linked)
- `server.js` — Optional zero-dependency Node.js static file server

## Rebuild the C++ Executable
From `d:\src`:
```bat
build_cpp.bat
```
This compiles `AutoTyper.cpp` into `website\downloads\AutoTyper.exe`.

## Hosting Options
1. **Static Hosting (GitHub Pages, Netlify, Cloudflare Pages, Vercel):**
   Deploy the `website` folder directly. No build step required.
2. **Node.js Hosting (VPS, Render, Railway, Fly.io, or local):**
   ```bash
   node server.js
   ```
   Serves on `http://0.0.0.0:3000` (or `process.env.PORT`).
