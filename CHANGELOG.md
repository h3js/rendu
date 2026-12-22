# Changelog

## v0.1.2

[compare changes](https://github.com/h3js/rendu/compare/v0.1.1...v0.1.2)

### 🚀 Enhancements

- Add `compileTemplateToModule` with tree-shakable render context ([d3d7e3e](https://github.com/h3js/rendu/commit/d3d7e3e))
- Out-of-order streaming with defer() ([#7](https://github.com/h3js/rendu/pull/7))
- **compiler:** Rewrite static imports in template code to awaited dynamic imports ([e033342](https://github.com/h3js/rendu/commit/e033342))

### 🔥 Performance

- **compiler:** Only inline runtime helpers when used ([f4b1026](https://github.com/h3js/rendu/commit/f4b1026))
- **runtime:** Flush defer() patches in linear time instead of re-racing all pending entries per patch ([51e1fc2](https://github.com/h3js/rendu/commit/51e1fc2))

### 🩹 Fixes

- **runtime:** Handle early rejections of echoed and text-deferred promises ([c9781de](https://github.com/h3js/rendu/commit/c9781de))
- **runtime:** Return a marker from text-mode defer() so string concatenation and nesting work ([b3990bd](https://github.com/h3js/rendu/commit/b3990bd))
- **compiler:** Terminate statements between tags when preserveLines is off ([6e9eed3](https://github.com/h3js/rendu/commit/6e9eed3))
- **module:** Let template declarations shadow context keys, support default imports and reject reserved names ([85b7c0d](https://github.com/h3js/rendu/commit/85b7c0d))
- **parser:** Accept loose </script> closing tags and reject unclosed <script server> blocks ([85aaaba](https://github.com/h3js/rendu/commit/85aaaba))
- **cli:** Log template errors that happen after the response body starts streaming ([76a6d1a](https://github.com/h3js/rendu/commit/76a6d1a))
- **render:** Explain late setCookie()/redirect() calls in streaming mode without blaming defer() ([b7d526f](https://github.com/h3js/rendu/commit/b7d526f))
- **parser:** Scan curly tags lexically (nested braces, strings, line comments) in linear time ([223cc16](https://github.com/h3js/rendu/commit/223cc16))
- **runtime:** Make {{ }} escape null/undefined, functions and promises consistently ([dc3e3eb](https://github.com/h3js/rendu/commit/dc3e3eb))
- **render:** Don't send "OK" status text with changed statuses and percent-encode redirect locations ([6fdf0dc](https://github.com/h3js/rendu/commit/6fdf0dc))
- **render:** Apply setCookie()/redirect()/$RESPONSE headers to Responses returned by templates ([029c3ee](https://github.com/h3js/rendu/commit/029c3ee))
- **runtime:** Keep defer() patches framed when <noscript> or raw text inside <select> may be parsed either way ([547d766](https://github.com/h3js/rendu/commit/547d766))
- **runtime:** Fail only the affected defer() patch when a racing deferred body is already locked ([7af6ad4](https://github.com/h3js/rendu/commit/7af6ad4))
- **runtime:** Cancel unread stream/Response chunks and deferred bodies when the output is cancelled or the render fails ([b278ce1](https://github.com/h3js/rendu/commit/b278ce1))
- **compiler:** Validate contextKeys and write output via **echo** so context values cannot hijack it ([dbe7073](https://github.com/h3js/rendu/commit/dbe7073))
- **runtime:** Decode text-mode bytes with one streaming TextDecoder in output order, like streaming mode ([0de50c1](https://github.com/h3js/rendu/commit/0de50c1))
- **runtime:** Write any typed array, DataView or ArrayBuffer as Uint8Array bytes in streaming mode, like text mode ([cfde3f4](https://github.com/h3js/rendu/commit/cfde3f4))
- **runtime:** Emit no defer() patch for a stream that fails with only a partial multibyte character ([c18e29e](https://github.com/h3js/rendu/commit/c18e29e))
- **compiler:** Keep preserveLines template lines aligned with stack traces and enable it in the CLI ([ad49b1b](https://github.com/h3js/rendu/commit/ad49b1b))
- **parser:** Make hasTemplateSyntax agree with parseTemplate for uppercase <?JS and empty curly tags ([f438c93](https://github.com/h3js/rendu/commit/f438c93))
- **render:** Make $COOKIES convert to a string and inspect like a plain object ([86ca727](https://github.com/h3js/rendu/commit/86ca727))
- **types:** Export RenderContextProvider type from the package entry ([78c0abf](https://github.com/h3js/rendu/commit/78c0abf))
- **module:** Ignore helper names in comments when detecting used context helpers ([542d831](https://github.com/h3js/rendu/commit/542d831))
- **parser:** Parse unclosed <? tags and <script server> openers in linear time ([7c87081](https://github.com/h3js/rendu/commit/7c87081))
- **runtime:** Keep deferred patches closed around <col>-first content, <svg>/<math> templates, raw text and CDATA ([81cf17a](https://github.com/h3js/rendu/commit/81cf17a))

### 💅 Refactors

- **parser:** Simplify curly tag scanning to braces, strings and line comments ([66df4c7](https://github.com/h3js/rendu/commit/66df4c7))
- **runtime:** Simplify htmlspecialchars to null/undefined, promise and String() escaping ([b462317](https://github.com/h3js/rendu/commit/b462317))
- **runtime:** Only release unread upstream bodies when the output stream is cancelled, not on render failure ([d676506](https://github.com/h3js/rendu/commit/d676506))
- **runtime:** Flush defer() patches from a settle-order queue instead of an add-order heap ([03406c7](https://github.com/h3js/rendu/commit/03406c7))
- **runtime:** Shrink byte normalization and let TextDecoder take ArrayBuffer/views directly in text mode ([11c83b6](https://github.com/h3js/rendu/commit/11c83b6))
- **render:** Shrink $COOKIES proxy to a plain hook target with symbol-only get forwarding ([3030b2a](https://github.com/h3js/rendu/commit/3030b2a))
- **parser:** Restore regex-based <script server> opener instead of memoized attribute scanner ([5f20b0a](https://github.com/h3js/rendu/commit/5f20b0a))

### 🏡 Chore

- Update release script ([4aa7686](https://github.com/h3js/rendu/commit/4aa7686))
- Update dependencies ([13cdc1a](https://github.com/h3js/rendu/commit/13cdc1a))
- Remove unused eslint-config-unjs and update pnpm to v12 ([d0c0b4a](https://github.com/h3js/rendu/commit/d0c0b4a))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))
- Pi0x <x@pi0.io>

## v0.1.1

[compare changes](https://github.com/h3js/rendu/compare/v0.1.0...v0.1.1)

### 🩹 Fixes

- **parser:** Expand curly tags only in text and skip processing instructions ([2cbad05](https://github.com/h3js/rendu/commit/2cbad05))
- **compiler:** Consistent output handling in runtimes and preserveLines ([87ddec0](https://github.com/h3js/rendu/commit/87ddec0))
- **render:** Content-type header and enumerable cookies ([08edb08](https://github.com/h3js/rendu/commit/08edb08))
- **cli:** Handle render errors ([7257d93](https://github.com/h3js/rendu/commit/7257d93))

### 🏡 Chore

- Update deps ([9881c50](https://github.com/h3js/rendu/commit/9881c50))
- Update srvx ([1ab78be](https://github.com/h3js/rendu/commit/1ab78be))
- Update deps ([f2035a8](https://github.com/h3js/rendu/commit/f2035a8))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.7

[compare changes](https://github.com/h3js/rendu/compare/v0.0.6...v0.0.7)

### 📦 Build

- Update deps ([f62c8e0](https://github.com/h3js/rendu/commit/f62c8e0))

### 🏡 Chore

- Fix typos, remove duplicate list item, improve clarity ([#2](https://github.com/h3js/rendu/pull/2))

### 🤖 CI

- Bump setup-node ([#1](https://github.com/h3js/rendu/pull/1))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))
- Abeer0 ([@iiio2](https://github.com/iiio2))
- Karl Horky ([@karlhorky](https://github.com/karlhorky))

## v0.0.6

[compare changes](https://github.com/h3js/rendu/compare/v0.0.5...v0.0.6)

### 🔥 Performance

- Use `srvx.FastResponse` ([bd14787](https://github.com/h3js/rendu/commit/bd14787))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.5

[compare changes](https://github.com/h3js/rendu/compare/v0.0.4...v0.0.5)

### 🚀 Enhancements

- Support `context` keys to allow compiling in strict context ([ced8143](https://github.com/h3js/rendu/commit/ced8143))

### 🏡 Chore

- Prettierignore snapshots ([c0f6ec0](https://github.com/h3js/rendu/commit/c0f6ec0))
- Apply automated updates ([7a9a20f](https://github.com/h3js/rendu/commit/7a9a20f))

### ✅ Tests

- Update snapshots ([8022211](https://github.com/h3js/rendu/commit/8022211))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.4

[compare changes](https://github.com/h3js/rendu/compare/v0.0.3...v0.0.4)

### 🚀 Enhancements

- Curly syntax support ([0cd788e](https://github.com/h3js/rendu/commit/0cd788e))

### 🏡 Chore

- Apply automated updates ([1659fa8](https://github.com/h3js/rendu/commit/1659fa8))
- Avoid duplicate `htmlspecialchars` ([c311d7a](https://github.com/h3js/rendu/commit/c311d7a))
- Update jsdocs ([786c134](https://github.com/h3js/rendu/commit/786c134))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.3

[compare changes](https://github.com/h3js/rendu/compare/v0.0.2...v0.0.3)

### 🚀 Enhancements

- Cookie support ([f312ef2](https://github.com/h3js/rendu/commit/f312ef2))
- HasTemplateSyntax ([55d5085](https://github.com/h3js/rendu/commit/55d5085))

### 💅 Refactors

- Improve tokenizer ([7d4d053](https://github.com/h3js/rendu/commit/7d4d053))
- Remove extra `globalThis` ([479dadb](https://github.com/h3js/rendu/commit/479dadb))
- Split parser from compiler ([ae0e19b](https://github.com/h3js/rendu/commit/ae0e19b))

### 🏡 Chore

- Apply automated updates ([ab54170](https://github.com/h3js/rendu/commit/ab54170))
- Prettier ignore readme for now ([a4cc4f4](https://github.com/h3js/rendu/commit/a4cc4f4))
- Apply automated updates ([b6e8181](https://github.com/h3js/rendu/commit/b6e8181))
- Update readme ([093b92f](https://github.com/h3js/rendu/commit/093b92f))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.2

[compare changes](https://github.com/h3js/rendu/compare/v0.0.1...v0.0.2)

### 🚀 Enhancements

- `compileTemplateToString` ([317840c](https://github.com/h3js/rendu/commit/317840c))

### 🏡 Chore

- Apply automated updates ([ef7938e](https://github.com/h3js/rendu/commit/ef7938e))
- Lint ([1679cd6](https://github.com/h3js/rendu/commit/1679cd6))
- Apply automated updates ([8e03135](https://github.com/h3js/rendu/commit/8e03135))
- Fix release script ([06c7d5b](https://github.com/h3js/rendu/commit/06c7d5b))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))

## v0.0.1

### 🏡 Chore

- Lint ([718f999](https://github.com/h3js/rendu/commit/718f999))

### ❤️ Contributors

- Pooya Parsa ([@pi0](https://github.com/pi0))
