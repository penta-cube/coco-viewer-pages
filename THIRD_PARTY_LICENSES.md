# Third-Party Licenses

This project uses the following third-party libraries. Their respective
licenses require attribution when distributed.

> This file is a human-readable inventory, not a complete distribution notice.
> The Embed release pipeline generates `licenses/THIRD_PARTY_NOTICES.txt` from
> the exact npm installation and Cargo.lock-resolved WASM dependency graph.

## Rust Dependencies (compiled into WASM)

| License | Packages |
|---------|----------|
| MIT OR Apache-2.0 | wasm-bindgen, wgpu, serde, regex, image, png, nalgebra, rstar, and others |
| MIT | serde-wasm-bindgen, nom, tiff, rgb, and others |
| Apache-2.0 | ab_glyph, spirv, simba, approx, and others |
| BSD-3-Clause | nalgebra, tiny-skia, exr, and others |
| BSD-2-Clause | arrayref, av1-grain, and others |
| ISC | earcutr, libloading |
| Zlib | bytemuck, slotmap |

## Rust Dependencies (coco CLI only: SVG scene items)

`resvg` draws svg scene items into `coco render` pictures. It and its dependencies
are compiled into the `coco` executable, not into WASM.

| License | Packages |
|---------|----------|
| Apache-2.0 OR MIT | resvg, usvg, svgtypes, simplecss, kurbo, roxmltree, data-url, siphasher, png, unicode-bidi, unicode-script, unicode-bidi-mirroring, unicode-ccc, unicode-vo, euclid (Linux/macOS) |
| MIT | fontdb, rustybuzz, xmlwriter, imagesize, float-cmp, pico-args, core_maths, fontconfig-parser (Linux/macOS) |
| (MIT OR Apache-2.0) AND Unicode-3.0 | unicode-properties |
| Zlib OR Apache-2.0 OR MIT | tinyvec |

## JavaScript engine (coco CLI)

`rquickjs`, `rquickjs-core`, `rquickjs-sys` and the embedded QuickJS-NG engine use the MIT license.

```text
The MIT License (MIT)

Copyright (c) 2020 Mees Delzenne (rquickjs)
Copyright (c) 2017-2024 Fabrice Bellard
Copyright (c) 2017-2024 Charlie Gordon
Copyright (c) 2023-2025 Ben Noordhuis
Copyright (c) 2023-2025 Saúl Ibarra Corretgé

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## JavaScript Dependencies (bundled by Vite)

| Package | License |
|---------|---------|
| react | MIT |
| react-dom | MIT |
| lucide-react | ISC |
| ajv standalone generated validator code | MIT |
| vite | MIT |
| tailwindcss | MIT |
| typescript | Apache-2.0 |

## Generating Product Distribution Notices

```bash
cd ui
npm run build:embed-release
```

The generated archive includes package/version/license metadata and available
upstream LICENSE/COPYING/NOTICE text for bundled JavaScript, Ajv-generated code,
and the `wasm_viewer` Cargo dependency closure.

## License Compliance Notes

- **MIT**: Include copyright notice and license text
- **Apache-2.0**: Include copyright notice, license text, and NOTICE file if present
- **BSD-2/3-Clause**: Include copyright notice and license text
- **ISC**: Include copyright notice and license text

Final distribution approval remains a product/legal review responsibility.
