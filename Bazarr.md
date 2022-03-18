This tool is designed to work with [Bazarr](https://github.com/morpheus65535/bazarr)'s post-processing for automatic cleaning on any subtitles downloaded.  
If you don't use bazarr and want to clean your entire library, you can simply use the `--sweep` command. See the [Bulk Cleaning](https://github.com/DrKain/subclean/wiki/Bulk-Cleaning) page for more info.  

## Binaries
  
1. Grab the latest build from the [releases](https://github.com/DrKain/subclean/releases) page.  
2. Unzip and place the executable somewhere Bazarr can access it.   
3. In Bazarr navigate to Settings → Subtitles → Post Processing  
4. Enter the command: `subclean "{{subtitles}}" -w -n` and save  
 
## Verify  

If done correctly you should see something similar [to this](https://i.imgur.com/MaUzQCH.png) in the logs whenever a subtitle is downloaded.  

If you get the following message:  
  
```
subclean is not recognized as an internal or external command
```
  
...make sure you have added the directory to the windows [PATH environment variable](https://www.youtube.com/watch?v=gb9e3m98avk)  

## NodeJS  

If you have [NodeJS](https://nodejs.org/en/) installed, you can simply install, update or uninstall subclean using the following commands:   
  
1. `npm install -g subclean`  
2. `npm upgrade -g subclean`  
3. `npm remove -g subclean`  

## Example  
  
![1](https://i.imgur.com/mnrp43s.png)  

