# tools-directory-vue-widget

## Use it when

You run a site for people collecting handy web tools and want a face search or detector right on the page: A small directory of embeddable tools for safety and verification.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

## Quick start

- [ ] `npm install`
- [ ] Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- [ ] `npm run dev`

```bash
npm run dev
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Also worth a look

You can try a hosted face search without installing anything in this Hugging Face Space: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. A working starting point rather than a finished product.
