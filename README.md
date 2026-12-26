# @willbooster/monaco-loader &middot; [![monthly downloads](https://img.shields.io/npm/dm/@willbooster/monaco-loader)](https://www.npmjs.com/package/@willbooster/monaco-loader) [![gitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/WillBooster/monaco-loader/blob/main/LICENSE) [![npm version](https://img.shields.io/npm/v/@willbooster/monaco-loader.svg?style=flat)](https://www.npmjs.com/package/@willbooster/monaco-loader)

[![npm version](https://img.shields.io/npm/v/@willbooster/monaco-loader.svg)](https://www.npmjs.com/package/@willbooster/monaco-loader)
[![license](https://img.shields.io/npm/l/@willbooster/monaco-loader.svg)](https://www.npmjs.com/package/@willbooster/monaco-loader)
[![Test](https://github.com/WillBooster/monaco-loader/actions/workflows/test.yml/badge.svg)](https://github.com/WillBooster/monaco-loader/actions/workflows/test.yml)
[![semantic-release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://github.com/semantic-release/semantic-release)
[![wbfy](https://img.shields.io/badge/wbfy-22.13.0-1e90ff.svg)](https://github.com/WillBooster/shared/tree/main/packages/wbfy)

The utility to easily set up `monaco-editor` in your browser.

This package is a fork of [`@monaco-editor/loader`](https://github.com/suren-atoyan/monaco-loader), published as `@willbooster/monaco-loader`.
It keeps the same loader API while updating the package metadata, build setup, and maintenance ownership for this fork.

## Synopsis

Configure and download monaco sources via its loader script, without needing to use webpack's (or any other module bundler's) configuration files

## Motivation

It's been a while we are working with `monaco editor`. It's a great library and provides a powerful editor out of the box. Anyway, there were couple of problems related to the setup process. The main problem is the need to do some additional `webpack` configuration; that's not bad, but some quite useful tools, like `CRA`, aren't happy with that fact. The library [`@monaco-editor/react`](https://github.com/suren-atoyan/monaco-react) was being created to solve that problem - `monaco editor wrapper for easy/one-line integration with React applications without needing to use webpack's (or any other module bundler's) configuration files`. In that library, there was a utility that cares about the initialization process of monaco and overcomes the additional use of webpack configuration. That utility grows over time and now it's a separate library. Now, you can easily setup monaco into your browser, create your own editors, wrappers for React/Vue/Angular of whatever you want.

## How it works

Monaco editor provides a script called `loader`, which itself provides tooling to download monaco sources. The library, under the hood, handles the configuration and loading part and gives us an easy-to-use API to interact with it

## Documentation

#### Contents

- [Installation](#installation)
- [Supported versions](#supported-versions)
- [Introduction](#introduction)
- [Usage](#usage)
  - [.config](#config)
  - [.init](#init)
- [Notes](#notes)
  - [For `electron` users](#for-electron-users)
  - [For `Next.js` users](#for-nextjs-users)

### Installation

```bash
npm install @willbooster/monaco-loader
```

or

```bash
yarn add @willbooster/monaco-loader
```

NOTE: For TypeScript type definitions, this package uses the [monaco-editor](https://www.npmjs.com/package/monaco-editor) package as a peer dependency. So, if you need types and don't already have the [monaco-editor](https://www.npmjs.com/package/monaco-editor) package installed, you will need to do so.

### Supported versions

This package tracks the latest maintained stack used by this repository:

- Node.js 24 or later
- `monaco-editor` 0.58.0
- Next.js 16 with React 19 for the integration app

The `monaco-editor` peer dependency is pinned to the supported version so package managers surface unsupported upgrades.

#### Upgrading to `monaco-editor` 0.58.0

The default asset base URL points at `monaco-editor` 0.58.0, so upgrading this package also upgrades the Monaco runtime your app loads. Review the [Monaco changelog](https://github.com/microsoft/monaco-editor/blob/v0.58.0/CHANGELOG.md) before upgrading; most notably, Markdown rendered by the editor (e.g., hovers and suggestion details) no longer loads remote images unless the `markdownImages.allowedOrigins` editor option allows their origins.

To stay on 0.56.0, pin both the runtime assets and the type definitions. Installing `monaco-editor` 0.56.0 in your app is not enough, because this package depends on exactly 0.58.0 and takes its types from there.

1. Load the 0.56.0 assets: `loader.config({ paths: { vs: 'https://cdn.jsdelivr.net/npm/monaco-editor@0.56.0/min/vs' } })`.
2. Override the dependency of this package. With npm, add this to the `package.json` at the root of your project:

   ```json
   {
     "overrides": {
       "@willbooster/monaco-loader": {
         "monaco-editor": "0.56.0"
       }
     }
   }
   ```

   Other package managers use a different setting or file; see their documentation on overrides or resolutions.

### Introduction

The library exports types and the utility called `loader`, the last one has two methods

- [.config](#config)
- [.init](#init)

### Usage

```javascript
import loader from '@willbooster/monaco-loader';

loader.init().then(monaco => {
  monaco.editor.create(/* editor container, e.g. document.body */, {
    value: '// some comment',
    language: 'javascript',
  });
});
```

[codesandbox](https://codesandbox.io/s/simple-usage-os49p)

#### .config

By using the `.config` method we can configure the monaco loader. By default all sources come from CDN, you can change that behavior and load them from wherever you want

```javascript
import loader from '@willbooster/monaco-loader';

// you can change the source of the monaco files
loader.config({ paths: { vs: '...' } });

// you can configure the locales
loader.config({ 'vs/nls': { availableLanguages: { '*': 'de' } } });

// or
loader.config({
  paths: {
    vs: '...',
  },
  'vs/nls': {
    availableLanguages: {
      '*': 'de',
    },
  },
});

loader.init().then((monaco) => {
  /* ... */
});
```

[codesandbox](https://codesandbox.io/s/config-o6zn6)

#### Configure the loader to load the monaco as an npm package

```javascript
import loader from '@willbooster/monaco-loader';
import * as monaco from 'monaco-editor';

loader.config({ monaco });

loader.init().then((monacoInstance) => {
  /* ... */
});
```

[codesandbox](https://codesandbox.io/s/npm-gswrvh)

#### .init

The `.init` method handles the initialization process. It returns the monaco instance, wrapped with cancelable promise

```javascript
import loader from '@willbooster/monaco-loader';

loader.init().then((monaco) => {
  console.log('Here is the monaco instance', monaco);
});
```

[codesandbox](https://codesandbox.io/s/init-q2ipt)

```javascript
import loader from '@willbooster/monaco-loader';

const cancelable = loader.init();

cancelable.then((monaco) => {
  console.log('You will not see it, as it is canceled');
});

cancelable.cancel();
```

[codesandbox](https://codesandbox.io/s/init-cancelable-9o42y)

#### Notes

##### For `electron` users

In general it works fine with electron, but there are several cases that developers usually face to and sometimes it can be confusing. Here they are:

1. **Download process fails** or if you use @monaco-editor/react **You see loading screen stuck**
   Usually, it's because your environment doesn't allow you to load external sources. By default, it loads monaco sources from CDN. You can see the [default configuration](https://github.com/WillBooster/monaco-loader/blob/main/src/index.ts). But sure you can change that behavior; the library is fully configurable. Read about it [here](#config). So, if you want to download it from your local files, you can do it like this:

```javascript
import loader from '@willbooster/monaco-loader';

loader.config({ paths: { vs: '../path-to-monaco' } });
```

or, if you want to use it as an npm package, you can do it like this:

```javascript
import loader from '@willbooster/monaco-loader';
import * as monaco from 'monaco-editor';

loader.config({ monaco });

loader.init().then((monacoInstance) => {
  /* ... */
});
```

2. **Based on your electron environment it can be required to have an absolute URL**
   The utility function taken from [here](https://github.com/microsoft/monaco-editor-samples/blob/master/electron-amd-nodeIntegration/electron-index.html) can help you to achieve that. Let's imagine you have `monaco-editor` package installed and you want to load monaco from the `node_modules` rather than from CDN: in that case, you can write something like this:

```javascript
function ensureFirstBackSlash(str) {
  return str.length > 0 && str.charAt(0) !== '/' ? '/' + str : str;
}

function uriFromPath(_path) {
  const pathName = path.resolve(_path).replace(/\\/g, '/');
  return encodeURI('file://' + ensureFirstBackSlash(pathName));
}

loader.config({
  paths: {
    vs: uriFromPath(path.join(__dirname, '../node_modules/monaco-editor/min/vs')),
  },
});
```

or, just use it as an npm package.

There were several issues about this topic that can be helpful too - [1](https://github.com/suren-atoyan/monaco-react/issues/48) [2](https://github.com/suren-atoyan/monaco-react/issues/12) [3](https://github.com/suren-atoyan/monaco-react/issues/58) [4](https://github.com/suren-atoyan/monaco-react/issues/87)

And if you use `electron` with `monaco` and have faced an issue different than the above-discribed ones, please let us know to make this section more helpful.

##### For `Next.js` users

The part of the source that should be pre-parsed is optimized for server-side rendering, so, in usual cases, it will work fine, but if you want to have access, for example, to [`monacoInstance`](#config) you should be aware that it wants to access the `document` object, and it requires browser environment. Basically you just need to avoid running that part out of browser environment. One option is described in the [Next.js lazy loading guide](https://nextjs.org/docs/app/guides/lazy-loading#loading-external-libraries).

And if you use `monaco` with `Next.js` and have faced an issue different than the above-described one, please let us know to make this section more helpful.

## License

[MIT](./LICENSE)

This fork preserves the original MIT license and upstream copyright notice.
