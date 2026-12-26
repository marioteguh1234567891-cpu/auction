# auction
Oraurus-Yann skill and rendering tools

## Oraurus-Yann

The Oraurus-Yann Copilot skill, examples, assets, and video renderer are in
`.github/skills/oraurus-yann/`.

Install Python dependencies (`playwright`, `numpy`, and `pillow`), install
Playwright Chromium, and make `ffmpeg` available on your PATH. Render the
included example with:

```sh
python3 .github/skills/oraurus-yann/scripts/render.py \
  .github/skills/oraurus-yann/assets/contoh/hujan_berdua.json output.mp4
```

See `.github/skills/oraurus-yann/PANDUAN.md` for setup and usage details.
