# Building & Viewing Locally

## Prerequisites

- [Git](https://git-scm.com/), version `>=2.x`
- [Node.JS](https://nodejs.org/en/), version `>=15.x` 
- [NPM](https://www.npmjs.com/), version `>=6.x`
- Either [Chrome](https://www.google.com/chrome/) or [Firefox](https://www.mozilla.org/en-US/firefox/)

## Steps

### Clone the GitHub repository

```shell
$ git clone https://github.com/YashTotale/introspect.git
$ cd introspect
```

### Install dependencies

```shell
$ npm install
```

### Build the project

```shell
$ npm run build
```

### Load the extension in the browser

On Chrome:
  - Go to `chrome://extensions/`
  - Turn on Developer Mode
  - Click 'Load Unpacked'
  - Select the build folder created in the previous step

On Firefox:
  - Go to `about:debugging`
  - Select 'This Firefox' in the sidebar
  - In the 'Temporary Extensions' section, click 'Load Temporary Add-on...'
  - Select `popup.html` in the build folder created in the previous step

You can also view a web version of the extension by running `npm start`.

**Note**: Firebase may not work as your local extension is not whitelisted
