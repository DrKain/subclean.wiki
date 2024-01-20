# [![subclean](https://raw.githubusercontent.com/DrKain/subclean/main/text-logo.png)](#)

[![NPM](https://img.shields.io/npm/v/subclean)](https://www.npmjs.com/package/subclean) [![NPM](https://img.shields.io/npm/dt/subclean)](https://www.npmjs.com/package/subclean)
[![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)](https://github.com/DrKain/subclean/wiki)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/DrKain/subclean/graphs/commit-activity)
[![License: MIT](https://img.shields.io/github/license/DrKain/subclean)](https://github.com/DrKain/subclean/blob/master/LICENSE)

As of [v1.3.2](https://github.com/DrKain/subclean/releases/tag/v1.3.2) and up, subclean will download filter lists from GitHub and save them to the disk.  
You can view the filters that will be downloaded [here](https://github.com/DrKain/subclean/tree/main/filters). The storage location changes depending on your OS.

Should you want to, you can create `custom.json` alongside the existing downloaded filters. Subclean will load your custom filters and apply them when cleaning. You can verify these rules are being loaded by passing the `--debug` parameter.

The same directories will contain log files. These are useful for debugging when something goes wrong and you want to find out why.

### Windows

Storage: `C:\Users\USERNAME\AppData\Roaming\subclean\`  
Custom: `C:\Users\USERNAME\AppData\Roaming\subclean\filters\custom.json`

### Linux

To be filled...

### MacOS

To be filled...
