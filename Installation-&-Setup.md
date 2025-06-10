**CmpStr** is available as an **npm package** and can be used in a variety of JavaScript environments including modern ESM-based projects, legacy CommonJS systems, and in the browser via UMD or ESM bundles. This page guides you through the installation process and outlines the different usage options.

If you're unsure which format to use, ESM is recommended if your environment supports it. The ESM and UMD bundles are optimized and minified for production use.

## Install via npm

The recommended way to use CmpStr is by installing it via [npm](https://www.npmjs.com/package/cmpstr):

```sh
npm install cmpstr
```

This installs the latest stable version and makes it available in your local `node_modules` directory.

## Import in Your Project

Depending on your environment, you can import CmpStr in different ways:

### TypeScript / ESM

If you're working with ES modules or TypeScript:

```ts
import { CmpStr } from 'cmpstr';
```

ESM support is fully native. Type definitions are included in the package, so you get IntelliSense and compile-time safety out of the box.

### CommonJS

For Node.js projects still using CommonJS:

```js
const { CmpStr } = require( 'cmpstr' );
```

CmpStr automatically detects the module system and will function correctly in most legacy setups.

### Browser

CmpStr provides ready-to-use browser bundles located in the `dist/` directory of the package.

You have two options:

#### UMD (Universal Module Definition)

Use the UMD bundle for compatibility with older scripts or when not using a bundler:

```html
<script src="./dist/CmpStr.umd.min.js"></script>
<script>
  const cmp = CmpStr.CmpStr.create().setMetric( 'levenshtein' );
  console.log( cmp.compare( 'kitten', 'sitting' ) );
</script>
```

This makes the CmpStr object globally available via the window object.

#### ESM (`type="module"`)

Use the ESM bundle for modern browsers that support ES modules:

```html
<script type="module">
  import { CmpStr } from './dist/CmpStr.esm.min.js';

  const cmp = CmpStr.create().setMetric( 'levenshtein' );
  console.log( cmp.compare( 'kitten', 'sitting' ) );
</script>
```

**Note:** ESM imports are scoped and won't pollute the global namespace.

## Load from CDN (jsDelivr)

You can also load CmpStr directly from a CDN without installing it locally. This is ideal for quick testing or embedding in client-side projects.

### UMD via jsDelivr

```html
<script src="https://cdn.jsdelivr.net/npm/cmpstr/dist/CmpStr.umd.min.js"></script>
```

### ESM via jsDelivr

```html
<script type="module">
  import { CmpStr } from 'https://cdn.jsdelivr.net/npm/cmpstr/dist/CmpStr.esm.min.js';
</script>
```

Tip: You can lock to a specific version for long-term stability using jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/npm/cmpstr@3.0.0/dist/CmpStr.umd.min.js"></script>
```