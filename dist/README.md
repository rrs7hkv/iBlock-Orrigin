# iBlock Orrigin — Firefox development build

## Install a development build

1. Download the **iBlock-Orrigin-Firefox** artifact from the latest successful [GitHub Actions build](https://github.com/rrs7hkv/iBlock-Orrigin/actions).
2. Extract the downloaded artifact.
3. In Firefox, open `about:debugging#/runtime/this-firefox`.
4. Select **Load Temporary Add-on…** and choose the `.xpi` file.

A temporary add-on is removed when Firefox closes. For a permanent installation, the XPI must be signed by Mozilla or installed through a supported enterprise policy.

## Build locally

```bash
tools/pull-assets.sh
make firefox
```

The unpacked Firefox extension is written to `dist/build/uBlock0.firefox/`.

iBlock Orrigin is a GPL-3.0 fork of [uBlock Origin](https://github.com/gorhill/uBlock). See [LICENSE.txt](../LICENSE.txt).
