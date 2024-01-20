# [![subclean](https://raw.githubusercontent.com/DrKain/subclean/main/text-logo.png)](#)

[![NPM](https://img.shields.io/npm/v/subclean)](https://www.npmjs.com/package/subclean) [![NPM](https://img.shields.io/npm/dt/subclean)](https://www.npmjs.com/package/subclean)
[![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)](https://github.com/DrKain/subclean/wiki)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/DrKain/subclean/graphs/commit-activity)
[![License: MIT](https://img.shields.io/github/license/DrKain/subclean)](https://github.com/DrKain/subclean/blob/master/LICENSE)

## Bulk Cleaning

Subclean 1.3.0+ supports the `--sweep` parameter to clean a whole directory (and many, many sub-directories inside it)

If you want this to run automatically with Bazarr then head on over to [this page](https://github.com/DrKain/subclean/wiki/Bazarr).

This will recursively look through sub-directories for subtitle files and add them to a queue. Once the file collection is complete, each subtitle file will be cleaned one by one.
The cleaned file will overwrite the existing file.

```sh
subclean --sweep "path/to/media"
```

You can also pass `--depth n` to limit how deep subclean will look when finding subtitles.  
For example `--depth 1` means subclean will only grab files from the first directory. By default the depth is set to 10. There is a hard limit of 1-25.
I recommend leaving this untouched.

## Depth Map

```
TV Series (depth 1)
|
├─Breaking Bad (depth 2)
│  │  poster.png
|  |  season01-poster.png
|  |  season02-poster.png
│  │
│  ├─Season 1 (depth 3)
│  │  │  Episode 1.srt
│  │  │  Episode 2.srt
│  │  │
│  │  └─Even Deeper (depth 4)
│  │      │  subtitle.srt
│  │
│  ├─Season 2 (depth 3)
│  │  │  Episode 1.srt
│  │  │  Episode 2.srt
```
