Table of Contents:

1. Overview
2. Design
3. Development
4. Production

## Overview

This frontend uses an Angular2-Typescript-Webpack stack for both development and production mode. 

Angular2 is a new frontend framework written in [Typescript](https://www.typescriptlang.org/) which superseeds Angular1.X. Make sure you don't confuse Angular2 with Angular1.X at any point when working on CLT! 1.X is considerably different and is not compatible with 2. 

Typescript is a language which _decompiles_ into javascript, and offers a more clean syntax and stronger typing to work with. If you know javascript, then you know most of typescript, so don't think it's an entirely new language to learn.

Webpack does some serious voodoo magic to make the frontend run fast. When a developer wants to run an Angular2 frontend, a couple things must happen:

* All typescript must be compiled into javascript
* Javascript files must be concatenated and chunked to reduce webpage load time (loading 1 huge js file which takes 300ms is eons faster than loading 25 js files taking 150ms each)
* Code must be uglified to avoid users looking into frontend source too deeply
* CSS must be concatenated together
* Whitespace and comments must be removed to reduce file size
* All JS and CSS files must be injected into index.html

Webpack does all of these things. For all typescript files which make up the frontend, webpack will generate and inject 3 main JS files: _vendor.js_, _polyfill.js_, and _app.js_. These 3 files will contain **all** javascript needed to run the frontend. More JS files may be generated for lazy loaded modules, but those are not loaded at the landing page of the website.

## Design

## Development

## Production