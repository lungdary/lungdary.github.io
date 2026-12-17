# vendor

`background-removal-1.4.5.mjs` is a single ES-module bundle used by `pop.html` for the "자동 누끼" (background removal) feature. It is served from this site instead of the jsDelivr `+esm` endpoint.

How it was built (unmodified sources from npm):

```
npm i @imgly/background-removal@1.4.5 onnxruntime-web@1.17.1 esbuild
echo "export * from '@imgly/background-removal';" > entry.js
npx esbuild entry.js --bundle --format=esm --platform=browser --minify --legal-comments=eof --banner:js="/*! license + source note (see top of file) */" --outfile=background-removal-1.4.5.mjs
```

Included packages and licenses:

- [@imgly/background-removal](https://github.com/imgly/background-removal-js/tree/v1.4.5) 1.4.5 — AGPL-3.0 (see `LICENSE-background-removal.md`; source: https://github.com/imgly/background-removal-js/tree/v1.4.5)
- [onnxruntime-web](https://github.com/microsoft/onnxruntime) 1.17.1 — MIT
- lodash, ndarray, zod, is-buffer — MIT; long.js — Apache-2.0 (license headers kept at the end of the bundle)

The AI model and WebAssembly files are downloaded at run time from `https://staticimgly.com/@imgly/background-removal-data/1.4.5/dist/`.
