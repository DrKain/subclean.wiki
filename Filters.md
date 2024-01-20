# [![subclean](https://raw.githubusercontent.com/DrKain/subclean/main/text-logo.png)](#)

[![NPM](https://img.shields.io/npm/v/subclean)](https://www.npmjs.com/package/subclean) [![NPM](https://img.shields.io/npm/dt/subclean)](https://www.npmjs.com/package/subclean)
[![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)](https://github.com/DrKain/subclean/wiki)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/DrKain/subclean/graphs/commit-activity)
[![License: MIT](https://img.shields.io/github/license/DrKain/subclean)](https://github.com/DrKain/subclean/blob/master/LICENSE)

Currently this tool uses two filters: [main](https://github.com/DrKain/subclean/blob/main/filters/main.json) and [users](https://github.com/DrKain/subclean/blob/main/filters/users.json).  
These two are combined and loaded by default each time subclean is run, the split files are for readability and organization.

**All filters must be lowercase.**

### Updates

As of 1.3.2 you can simply run `subclean --update` to download the latest filters from GitHub. You do not need to re-download subclean again.  
Please keep in mind this will update the **filters only**.  
You will only be notified of an update when the binaries have changed, this means you need to visit GitHub and download the latest version to access the new feasures/bug fixes.

### Regex

Subclean has very basic regex support. I wanted to avoid this as much as possible to prevent slow, intensive cleaning.  
If you start a filter with a caret (`^`) the filter will use regex to match a node instead of raw text.  
For example `^subtitles by` will match the line `Subtitles by DrKain` but not `Who were the subtitles by?`. This is because the second example could be a legitimate line by a character in a movie or episode.

### Main

The main filter is used to find links, websites, brands and sometimes phrases that are considered advertising.  
This filter must be careful to avoid false matches. For example `Fixed by` is not allowed because it's a common phrase.  
If a subtitle node matches any of these filters the entire node will be deleted, ruining potentially legitimate subtitles.

### Users

The users filter functions the same as the main filter, but it's limited to usernames that would otherwise not be matched by the main filter.  
For example: `Fixed by SomePerson42` would not be matched by the main filter because `Fixed by` would conflict with legitimate subtitles. Instead `someperson42` would go into the Users filter matching them by the username.

### Custom

You can use your own custom filters as of v1.3.2.  
Please visit the [app data](https://github.com/DrKain/subclean/wiki/App-data) page to see how.
