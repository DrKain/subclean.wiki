Currently this tool uses two filters: [main](https://github.com/DrKain/subclean/blob/main/filters/main.json) and [users](https://github.com/DrKain/subclean/blob/main/filters/users.json).  
These two are combined and loaded by default each time subclean is run, the split files are for readability and organization.  

All filters must be lowercase.
  
### Main  
  
The main filter is used to find links, websites, brands and sometimes phrases that are considered advertising.  
This filter must be careful to avoid false matches. For example `Fixed by` is not allowed because it's a common phrase.  
If a subtitle node matches any of these filters the entire node will be deleted!  
  
### Users  
  
The users filter functions the same as the main filter, but it's limited to usernames that would otherwise not be matched by the main filter.  
For example: `Fixed by SomePerson42` would not be matched by the main filter because `Fixed by` would conflict with legitimate subtitles. Instead `someperson42` would go into the Users filter matching them by the username.  
