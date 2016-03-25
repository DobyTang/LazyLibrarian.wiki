# API

Lazylibrarian now has a basic api. To use it...
http://host:port/api?apikey=your_api_key&cmd=help

This will list all available commands and any extra parameters required.  
Simple commands just return OK, more complex commands return results as JSON  
Time consuming commands such as library scanning and updating active authors return OK straight away, and then run in the background as a separate thread. If you need to know when they have completed, monitor the log. If there is a better way to do this, please let me know!  
  
Also if there are any functions you might like that aren't implemented, post a message on the issues page and I'll see what I can do.
 
