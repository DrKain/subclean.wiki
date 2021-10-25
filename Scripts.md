## Cleaning all subtitles
You can clean all the subtitles in a directory (and all sub-directories) using the following NodeJS script:  
  
```javascript  
const { promisify } = require('util');
const exec = require('child_process').execSync;
const { resolve } = require('path');
const fs = require('fs');
const readdir = promisify(fs.readdir);
const stat = promisify(fs.stat);

async function getFiles(dir) {
    const subdirs = await readdir(dir);
    const files = await Promise.all(subdirs.map(async (subdir) => {
        const res = resolve(dir, subdir);
        return (await stat(res)).isDirectory() ? getFiles(res) : res;
    }));
    return files.reduce((a, f) => a.concat(f), []);
}

// Replace 'DIRECTORY_HERE' with where you store your media
// EG: F:/Media/
getFiles('DIRECTORY_HERE').then(files => {
    const subtitles = files.filter(file => require('path').extname(file) === '.srt');
    for (let sub of subtitles) {
        const cmd = `subclean "${sub}" -w`;
        console.log(exec(cmd).toString());
    }
})
```  
  
This will search for any subtitle files and clean them. It's very fast and shouldn't take more than half a second for each file.