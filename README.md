<h1 align="center">
  <img src="src/img/ublock.svg" width="72" height="72" alt="iBlock Orrigin logo"><br>
  iBlock Orrigin
</h1>

<p align="center"><strong>Free, open-source content blocking for Firefox.</strong></p>

iBlock Orrigin is a community fork of [uBlock Origin](https://github.com/gorhill/uBlock), maintained under the GNU General Public License v3.0. It retains the upstream filtering engine and filter-list compatibility while adding its own name, Firefox identity, and visual branding.

## Firefox builds

Development builds are produced by GitHub Actions whenever changes are pushed to the `iblock-branding` branch.

1. Open the repository's [Actions](https://github.com/rrs7hkv/iBlock-Orrigin/actions) page.
2. Select **Build iBlock Orrigin for Firefox**.
3. Open the latest successful run and download the **iBlock-Orrigin-Firefox** artifact.
4. Extract the artifact. It contains an `.xpi` package.

For local development, build on Linux with the upstream build requirements installed:

```bash
git clone https://github.com/rrs7hkv/iBlock-Orrigin.git
cd iBlock-Orrigin
git checkout iblock-branding
tools/pull-assets.sh
make firefox
```

The unpacked extension is created at `dist/build/uBlock0.firefox/`. To load it temporarily, open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…**, and select its `manifest.json`.

## Upstream project and license

- Original project: [gorhill/uBlock](https://github.com/gorhill/uBlock)
- Original author and upstream maintainers: Raymond Hill and contributors
- License: [GNU GPL-3.0](LICENSE.txt)
- Upstream documentation: [uBlock Origin wiki](https://github.com/gorhill/uBlock/wiki)

This fork is not affiliated with or endorsed by the original uBlock Origin project. Upstream copyright notices and license terms are retained.
