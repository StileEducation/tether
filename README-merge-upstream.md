# Stile's fork of Tether v1

Stile's web client installs this fork from a pinned commit and bundles only `dist/js/tether.js`. `dist/` is committed, so nothing is built at install time.

## The build tooling was removed

`gulpfile.js` and the `devDependencies` in `package.json` are gone. They pinned gulp 3, a `gulp-sass` that needs a `node-sass` which only builds on Node 8, and around forty other packages with known vulnerabilities. None of that ever reached the web client, but every security scan of this repository reported it.

`src/` is kept so the fork's changes to `src/js/constraint.js` stay readable next to upstream's source. `dist/js/tether.js` is plain ES5 and is now the file to edit: change it by hand and mirror the change in `src/` so the two stay in step. `dist/js/tether.min.js` is no longer regenerated and the web client does not use it.

## Merging upstream

To rebuild `dist/` from `src/` after merging an upstream v1 tag, restore the tooling from upstream's `package.json` and `gulpfile.js` at that tag in a scratch checkout, and do not commit it. With Node 8:

    nvm use 8
    npm install
    npm rebuild node-sass
    npm run build

Use npm, not yarn: yarn failed to install these packages.
