# Interface
## Server Details
### Hostname
Address of the machine LazyLibrarian is running on. Default 0.0.0.0  
You probably don't need to change this.
### Port
Port to point your browser at for the web interface. Default 5299
eg localhost:5299
### Web Root
Prefix for web. usually used with a proxy frontend
eg /lazylib so you would hit ip:port/lazylib
### Enable http proxy
Set cherrypy tools.proxy.on True 
Note this is usually not needed for nginx, or for transparent proxying, and can cause redirects to 127.0.0.1 if set unnecessarily. If it is set, and you are NOT using apache2, you will need to set PROXY_LOCAL in your config.ini to reflect the header in use. This config option is not available in the web interface.
### Enable https access to lazylibrarian 
Allow login only over https

### Log Dir
Where to store log files. We create a rolling log of 10 files, each around 200K
The number of log files and maximum size are configurable in the config.ini file
but not on the web interface.
Older log entries are deleted as necessary to stay in these limits.
### Log Limit
This is how many lines of log to keep in memory for the on-screen display.
Larger screen logs use more memory and are slower to display.
### Log Files
This is how many files to rotate.
### Log Size
This is maximum size of each file.
### Log Level
0=Quiet, 1=Normal, 2=Debug
Values larger than 2 are currently undefined and may change in later versions.
They are used for detailed debugging and produce a lot of output

## Proxy Details
If you are behind a proxy, set these values as appropriate
### Proxy Host
### Proxy Type

## Access Control
### Enable user accounts
Switch on user accounts so each user can have different access rights, and also save their own read/to-read bookmarks, specify their preferred book type etc. See separate wiki page.
### Single user bypass login
If you have user accounts enabled, but are the only user on your system, this will log you in automatically. Useful if you need user accounts for bookmarks

If user accounts are NOT enabled...  
User name and password for logging into the web interface
###  User Name
### Password

If user accounts ARE enabled...
### Contact email for administrator
This is the email your users will use to contact you for lost passwords, requests etc.

## Startup
### Launch Browser
If ticked, launch a browser (or a new tab in a running browser) when LazyLibrarian starts up.
Leave unticked if running LazyLibrarian on a headless server or if you don't want to log in at startup.
### Enable API
If ticked, allow api access to LazyLibrarian, see wiki api page for details.  
Current api is displayed, or you can generate a new api key or edit the generated one.

## Appearance
A selection of display features can be turned on and off, disable the parts you don't need for a cleaner interface
* Show Author Images
* Show Book Images
* Show Magazine Images
* Show Series
* Show Magazines
* Show AudioBooks
* Show column toggles
* Show titles ignoring definite article (The, A)
* Show author surname first

### Interface
Currently LazyLibrarian ships with it's old default interface (now called "legacy") and a much more modern bookstrap interface which works better with smaller screens than the default. 
It has many different themes available, the bookstrap theme selector is not visible in the default theme.
Several newer features are ONLY available in the bookstrap interface, as some libraries used in the default interface are too old. Development work and new features are likely to be bookstrap only.
### Theme
Choose the active theme here. Legacy or Bookstrap. Bookstrap is recommended.

### System Info button
Show basic details about the system lazylibrarian is running on, including some software version information. This info can be very useful when tracing bugs and is included by default in the lazylibrarian debug logs.

### Check Version
We automatically check LazyLibrarian is up to date every time you start it, and also check every few days as set by the Version Check Interval in your config file. This button will confirm if you are up to date, or show a list of recent commits if you are not running the current version. 

### User Admin
This button is only visible if user accounts are enabled and takes you to a page where the admin can manage user accounts

# Importing 
## Book Search API
Currently only supports GoodReads and GoogleBooks
### GoodReads API
Access key for GoodReads

### GoodReads Sync
LazyLibrarian is supplied with a default goodreads api key which is read-only, and gives access to search functions.    
If you want to sync your goodreads bookshelves with lazylibrarian you will need to get your own key and secret from https://www.goodreads.com/api/keys. Once you have your own key/secret enter them in lazylibrarian config and save the config. You can then obtain your goodreads oAuth token/secret to get write access to your goodreads account.  
You can select whether a book is allowed to be on both shelves. If using the default goodreads to-read/read shelves goodreads will override this and only allow the book on one shelf (you've either read it or you haven't) If using your own shelves they can be used as owned/read instead if you wish, so a book can be on both shelves.  
Press "Request oAuth1". A new goodreads window will open where you can confirm you want to give access to lazylibrarian. Once confirmed, press "Request oAuth2" to read and store the credentials in lazylibrarian config.  
You can now configure the bookshelves to use. You can use existing goodreads shelves or lazylibrarian can create new ones. Lazylibrarian supports two shelves, one for books you want, and another for books you have. You can also define how often the sync should occur.  The "Test Authorisation" button will check your credentials are entered correctly.

### GoogleBooks API
If you have an access key for GoogleBooks, enter it here.
GoogleBooks has a different range of books to GoodReads for some authors.
Try both and see which suits your library best.

### LibraryThing Developer Key
If you have one we can use it as another source for downloading covers. All other librarything functions that we use don't need a developer key.

## File Formats
### eBooks
Comma separated list of file extensions for eBooks. Default epub, mobi, pdf
### AudioBooks
Comma separated list of file extensions for eBooks. Default mp3
You may find m4a is also useful depending on your audiobooks
### Magazines
Comma separated list of file extensions for Magazines. Default pdf  
Most magazines seem to be pdf

## Various settings to do with importing books
* Ignore books with future publication date
Don't try to download them yet. Authors are rescanned periodically so the book will be un-ignored after the date passes
* Ignore books with unknown publication date
Goodreads sometimes has incomplete information, you can choose to ignore these books
* Ignore books with no isbn
If you don't ignore these we will try to look up the isbn elsewhere, which can be slow
* Add ignored books to database
For any of the above "Ignore" switches, you can add the book to the database marked as Ignored, or not create a database entry at all.
* Try google image search as final option for missing book covers
If all else fails, try google image. You will get a cover, but it might not be correct. Google always gives you something even if it can't find the book you want. You can always search for a cover manually.
* Delete csv file or wishlist after successful import
Automatic tidy up. The list will not be deleted if any books in it could not be matched.
* Blacklist failed downloads in history table
This will allow an automatic retry of a different download. If the failure was a communication problem you might want to retry the same download, but if the failure was a corrupt file or an unwanted format you want to ret a different download. Could be automated at a future date.
* Blacklist processed downloads in history table
If the download succeeded but you don't like the copy, you can mark the book as wanted again. If this box is not ticked you will probably download the same copy. Tick this box to force a different one.
NOTE: The blacklists use the entries in the history table, so if you clear the history the blacklists will not work.

## Language
### Import Languages
Comma separated country shortcodes for languages of books to add to the library:
GoodReads e.g: eng, en-US, spa, ita
GoogleBooks e.g: en, es, it
Default: en, eng, en-US
Try adding "Unknown" to list if GoodReads is missing results, or put "All" if you 
don't want to check for language, but beware you could fill the library with lots of
books in languages you can't read, as some of authors are translated into many languages.
When you add an author to the database, LazyLibrarian uses this list to decide whether 
to include a book or not. Books that say they are in a language that is not in this list
will be ignored (unless language set to All). At the end of a library scan or adding an 
author the log will say how many books were ignored for language reasons. If you have debug 
logging on, each book that is ignored will be listed with the language we think it is.  
GoodReads and GoogleBooks currently seem to have lots of books with "Unknown" language.
Hopefully this will improve over time. LazyLibrarian tries to match as many as possible to
a language using the book ISBN (if we know it) which reduces the unknown ones. We use LibraryThing
for this. www.librarything.com

### Languages for Month Names
Comma separated list of language codes. Default: blank  
Magazine Issues usually have a month in the title, eg "PC Gamer July 2014"  
We use this month name to decide how old the magazine is, and so whether to download it.
English month names are built in. If you want to include French magazines, add fr_FR.utf8
The language name, eg "fr_FR.utf8" needs to exactly match the ones listed in your system locale (try locale -a to get a list of the languages installed on your machine) 
   
Alternatively you can supply a pre-built list of monthnames. Useful if you want magazine monthnames in a locale not available on the machine running lazylibrarian (eg docker containers).  Copy the supplied example.monthnames.json to your lazylibrarian data directory (the one containing your database and config.ini) and name it monthnames.json, edit as required. The example file is English and Spanish and looks like this...  
`[["en_GB.UTF-8", "en_GB.UTF-8", "es_ES.utf8", "es_ES.utf8"], ["january", "jan", "enero", "ene"], ["february", "feb", "febrero", "feb"], ["march", "mar", "marzo", "mar"], ["april", "apr", "abril", "abr"], ["may", "may", "mayo", "may"], ["june", "jun", "junio", "jun"], ["july", "jul", "julio", "jul"], ["august", "aug", "agosto", "ago"], ["september", "sep", "septiembre", "sep"], ["october", "oct", "octubre", "oct"], ["november", "nov", "noviembre", "nov"], ["december", "dec", "diciembre", "dic"]]`  
  
Note that each language is listed twice, once with full month name and again with the "short" name, and all month names are lower-case and un-accented 

## Date Formats
* Format for Added Columns
Dates when we added a book/magazine to the library
* Format for Issue Date
How to display magazine issue dates  
Dates are stored internally in a format useful for sorting, but for display you might want to show something more readable. 

# Downloaders
All downloaders have a "test" button that does a basic connection test to make sure the settings are correct. 
# Usenet
## Use SABnzbd+
If this is ticked the following options become available
* Host  
If your sabnzbd is running on the same machine as lazylibrarian, put localhost  
Otherwise put the ip address of the sabnzbd machine 
* Port  
Port sabnzbd is listening on
* Username  
Login details for sabnzbd
* Password  
* Category  
Tell sabnzbd to save the books/magazines under this category
* SubDir  
Path to sabnzbd if needed, eg if sabnzbd is host:port/subdir, put the subdir part here.
Leave blank if sabnzbd is just at host:port 
* Retention Max Age  
Ignore nzb results older than this

## Use NZBGet
If this is ticked the following options become available
* Host  
If nzbget is running on the same machine as lazylibrarian, put localhost  
Otherwise put the ip address of the nzbget machine
* Port  
Port NZBGet is listening on 
* Username  
Login details for nzbget
* Password
* Category  
Tell NZBGet to save the books/magazines under this category
* Priority  
NZBGet download priority
  
## Use Synology DownloadStation
If this is ticked the following options become available
* Host  
If lazylibrarian is running on the synology NAS, put localhost  
Otherwise put the ip address of the NAS here
* Port  
Synology defaults are 5000 for http, 5001 for https
* Username  
Login details for the synology NAS
* Password
* Directory  
Usually Multimedia/Download
* Use DownloadStation for usenet  
You can choose to use DownloadStation for usenet, or torrents/magnets, or both
* Use DownloadStation for torrents  
Use for torrents (and magnets)
  
## Use NZB BlackHole
If your nzb downloader monitors a directory for nzb files, tick this 
* NZB Blackhole Directory  
This is the directory your downloader should look in, LazyLibrarian will
put nzb files in here to be collected.

# Torrents
## Use Deluge
Tick this if you use deluge to download torrents.  There are two methods of talking to deluge,  via the daemon,  or via the webui. If you provide a username and password LazyLibrarian will use the daemon, if you just provide a password and leave username blank then LazyLibrarian will use the webui.  
* Host  
If deluge is on the same machine as lazylibrarian, put localhost  
Otherwise put the ip address of the nzbget machine
* Port  
Port that deluge is listening on
* Username  
Only used for deluge daemon
* Password  
Needed for both daemon and webui

## Use Transmission
Tick this to use Transmission to download torrents
* Host  
Address of the transmission daemon.  
If transmission is on the same machine as lazylibrarian, put localhost  
Otherwise put the ip address of the transmission_daemon  
* Port  
Port transmission is listening on  
* Username  
Login details for transmission
* Password

## Use uTorrent
Tick this to use uTorrent to download torrents
* Host  
URL of the uTorrent downloader  
* Port  
Port uTorrent is listening on
* Username  
Login details for uTorrent
* Password  
* Label  
Save books/magazines with this label

## Use qBitTorrent
Tick this to use qBitTorrent to download torrents
* Host  
URL of the qBitTorrent downloader  
* Port  
Port qBitTorrent is listening on
* Username  
Login details for qBitTorrent
* Password  
* Label  
Save books/magazines with this label

## Use rTorrent
Tick this to use rTorrent to download torrents. NOTE: rTorrent does not work well with magnet links, so we try to convert them to torrent files using libtorrent. See notes in the "blackhole" section earlier in this wiki.
* Host  
URL of the rTorrent downloader  
See separate page in this wiki for further details  
* Username  
Login details for rTorrent
* Password  
* Label  
Save books/magazines with this label
* Directory  
Save books/magazines to this directory, or leave blank to use rTorrent defaults

## Use Torrent Blackhole
If your torrent downloader monitors a directory for torrent files, tick this
* Torrent Blackhole Directory  
This is the directory your downloader should look in, LazyLibrarian will
put torrent files in here to be collected.
* Convert magnet links to torrent files
This needs an external library "libtorrent" which is not supplied with LazyLibrarian as it is architecture specific. If you don't have the library installed, LazyLibrarian will ignore the request to convert.  
Libtorrent is available in most linux distributions, MacOS, Windows, but is not installed by default on some NAS systems. See http://www.libtorrent.org/ for details on building libtorrent.

## Minimum Seeders  
Reject torrents if less than this number of seeders
## Keep seeding
What to do after processing the downloaded book/mag  
If ticked, do nothing, keep seeding the files  
If unticked, ask the downloader to delete the torrent
## Directory  
LazyLibrarian expects the downloaders to put books/magazines here
 
# Providers
## Newznab Providers
For each newznab provider, enter the following details. When you fill a provider slot
and save it, a new empty slot appears.
* URL  
eg https://api.nzbplanet.net
* API  
Your personal api as supplied by the newznab provider  
Newznab and nZEDb use different categories for ebooks and magazines. LazyLibrarian queries them for capabilities, but not all providers give enough info.
If you get errors in the log from newznab searches saying "unknown function" or similar, please read the "filters" section.

## Torznab Providers
Torznab is a method for indexing and searching torrents. See https://github.com/Jackett/Jackett
* URL  
URL of the torznab/jackett indexer
* API  
Your api key for the torznab/jackett indexer

## RSS Providers
Only plain rss feeds or rss feeds with embedded credentials are known to work, eg  
http://kat.cr/books/?rss=1  
https://www.usenet-crawler.com/rss?t=7020&dl=1&i=xxxxxx&r=xxxxxxxxxxxxxxxxxxxxxxxx  
Feedback on other sites (working or not) would be appreciated
* URL  
URL of feed, or feed with embedded credentials
* Username  
Login details are currently unused, pass credentials in the url if needed
* Password  
* NOTE: Goodreads wishlists or Listopia pages can also be entered as an RSS provider feed. They will be scanned periodically for changes like a true rss feed. As some lists can be quite long you can limit the number of pages to return

## Torrent Providers
Currently only the built in sites are known to work.
Feedback on other sites (working or not) would be appreciated.
New sites _may_ be added on request

## Direct Download Providers
Currently only libgen is known to work. There are two default entries for libgen, so you can use the main search and also the foreignfiction search which gives results in a different format. Note that "foreign" in this context means non-russian

## Blocked Providers button
If a provider returns an error we block access to it for a limited time. Usually it's a communication error or a daily limit exceeded. The button shows a popup of blocked providers and allows you to unblock them if you wish rather than wait for the timer to expire.

# Processing
## Intervals
Setting an interval to zero will prevent the task from running 
* NZB/Tor search  
How often to search nzb or tor providers for wanted books/magazines. Does not run if nothing is marked as "Wanted".
* RSS Search  
How often to search rss feeds for wanted books/magazines. The Goodreads wishlists / Listopia always run, but the RSS feed entries only run if something is marked as "Wanted"  
* Post Processing  
When items have been found and sent to the downloaders, how often should we check the download directory
to see if they have arrived. If there are no items marked as "snatched" this job will not be run.
* Version Check  
How often to check for a new LazyLibrarian version. Setting this to zero will also disable version check at startup.
* Auto Update to new version
Only applies to the automated update check. The manual check will not auto update, it gives you the option.

## Status
* Missing Book Status  
When you scan the library or add an author, if a book has been removed since the last scan what should we 
set it's status to? Skipped Wanted Have Ignored. "Wanted" will try to re-download the book. "Have" means 
"I've got it, but I've moved it since you last looked"  "Skipped" and "Ignored" can be used to filter books
into ones you don't want (yet) and ones you never want.  

* New Book Status  
When we update an author, what status should we set all the new books to. 
* New AudioBook Status
Same options as for New Book Status
* New Authors Book Status
When you add a new author, what status should we set their back-catalog. The first time you do a library scan you probably don't want to set "Wanted" as it will try to download every book by every author (except the books you've already got in your library)
 


* Calibredb import program  
If you use Calibre and LazyLibrarian on the same machine and they share the same books, put the full pathname of  your calibredb program here, or just calibredb if it's in your system path. LazyLibrarian will not import the books, it will ask calibredb to import the books and then update the LazyLibrarian database to match.
The default method is to give calibredb the location of the book library, however since calibre v3.x calibredb can only access the book library if there is no running calibre, and no running calibre content server. 

The new v3.x method is to talk to calibre (or the content server) and ask them to add/remove/update books for us. 

If calibre-server is started with --enable-local-write  and --listen-on=:: or --listen-on=0.0.0.0 it can be accessed via http://localhost:9000 and http://192.168.0.10:9000 as well as any other IP addresses configured on that machine. That way and for Lazylibrarian purposes, localhost can be accessed without authentication.

If calibre-server is started with a network only address (non loopback/localhost), eg --listen-on=192.168.0.10 then authentication is needed to make changes. The content server needs to be started with --enable-auth or in calibre enable user/passwords in Preferences->Sharing over the net and also set up an account in calibre creating a user and password with write access and put the user/password in lazylibrarian config.

The calibre content server address should look like http://hostname:port/#library (the #library part is optional and will use the default library if not included)

* Calibre Auto Add  
If you use Calibre on a different machine, or want to maintain separate LazyLibrarian and Calibre libraries, complete this to have LazyLibrarian downloaded books added into the Calibre library. Set Calibre to watch this directory for new books arriving. This should _not_ be used if your LazyLibrarian base destination folder is already an existing Calibre library or you will end up with two copies of each book. In this case use the calibredb option above.

## Folders
* Base Destination Folder  
This is where you store your book library. May be an existing shared Calibre Library.
* Alternate Import/Export Folder  
Temporary directory to import new ebooks, one at a time or multiple books if each is in their own subdirectory. LazyLibrarian may delete the directory after importing. Books in this directory should contain embedded metadata, or the directory should contain an .opf file with the same name as the book. Lazylibrarian will try to import the book (and if necessary the author) into the library using the author and title in the metadata. As a last resort LazyLibrarian will try to work out the author and title from the filename by matching it to the naming style in "eBookDestination File", see below.  
Also used as a directory to write a wishlist into (list of wanted books) or to import a wishlist from.
Wishlists are csv files containing author and book_title, optionally isbn or bookID, other fields ignored.
  
### Name Formatting
* Series Pattern
* Series Name Pattern
* Series Number Pattern
Allows a flexible display of series details in book filenames or foldernames eg (Lord of the Rings Book #1)

* eBook/AudioBook Foldername Pattern  
Naming style when creating new subdirectories in the book library (a.k.a. the base destination folder)
* eBook Filename Pattern  
Naming style for new books in the above folder
* AudioBook Filename Pattern
Naming style for audiobooks as they may be in multiple chapters or parts
* Keep Original Files  
If ticked, books found by the downloaders or placed in the Alternate Import Folder will be
_copied_ into the library. If NOT ticked they will be _moved_ into the library, ie the original
downloaded versions will be deleted. 
* Only import one book format  
If ticked, and an nzb or torrent contains multiple formats of a book, only import one format. LazyLibrarian will import the first matching format from the ebook format list. If unticked, import all formats found in the list.
eg if a download contains the same book as mobi,epub,azw3  and your ebook format list is  epub,mobi  
with the option ticked you will import epub (first match in the ebook format list)  
with the option unticked you will import mobi,epub but not azw3 as that's not in the ebook format list

* Magazine Destination Folder  
Naming style for magazine folders, either inside the book library, or in a separate folder 
 
* Magazine Destination File  
Naming style for new magazine issues in the above folder  
  
* Magazines Inside Book Folder  
Leave unticked if the magazine folder is a full path to a directory.
Tick if the magazine folder is a sub-folder inside the book library.
Magazine sub-folder names should start with an underscore or a period, or should contain the special file .ll_ignore  so we can identify them as containing magazines rather than books and ignore them on a book scan.

* Quick open single issues of magazines
If only one issue available, open it, otherwise show a page for the magazine title with just the one issue



## Miscellaneous
* Cache Expire After  
Author and book details from googlebooks and goodreads are cached to reduce calls to their servers.
The servers have access limits, both frequency of access and number of hits per day. Caching results means
we should stay well under the limits. 
If our cached entries are older than this number of days, we will reload the details from the servers.
  
* Remove Failed Tasks After  
When the postprocessor has completed processing any downloaded books, it will look for any that have not yet arrived in the download folder. If they were requested more than this number of hours ago, assume they are not going to complete. Re-mark the book as "Wanted", mark this download as "Failed", and ask the relevant downloader to delete the incomplete task. The next time the "search" tasks run, they will try to download a different copy.   Use 0 to disable removing failed tasks   
NOTE: Removing failed tasks is not supported on versions of sabnzbd earlier than 0.8.0
  
* Search Match Ratio  
When comparing results from torrent and nzb searches, how accurate do we want to match the names.
We need a bit if "wiggle room" to cater for different accents on characters, different spellings of 
author names, eg JRR Tolkien is the same as J. R. R. Tolkien  but if we set this figure too low we will
get matches against the wrong books, so it's configurable. Somewhere around 80% to 90% works well for me.

* Download Match Ratio  
When the downloaders grab a torrent or nzb, we don't have full control over the downloaded filename, so we need some wiggle room here too. When scanning the download directory for matches, how close should the name match.

* Git Program  
Full pathname to git if not found in your system path.   
Used to check your LazyLibrarian version is up-to-date. If you are running on Windows and don't already have git you can download it from 
https://git-scm.com/download/win

* Conversion Program  
When we download a magazine, we can create a cover image from the first page. If you don't want covers,
put _None_ in here. LazyLibrarian will try to use ghostscript for cover creation if it is installed in your system "path", or if a local copy is found in the lazylibrarian folder. If you have Imagemagick installed on your LazyLibrarian machine and your python installation includes either PythonMagick or Wand we can detect and use those interfaces automatically. Some (all?) Synology NAS units have incomplete or old installations of imagemagick and/or ghostscript which imagemagick uses. In this case there is another work-around. See the "Synology Users" wiki entry.

* Full Scan  
If this is ticked, when you do a library scan it will check all the books in the library and remove the "Open" status on the database entries for any books that have been deleted since the last scan. 

* One Book Per Directory  
If you keep multiple versions of the same book in your library, eg a mobi and an epub of the same book in the same folder, tick this box. LazyLibrarian will then scan faster, as it will only process one book per folder.

* Add Authors  
When scanning the library, if a book is found by an author who isn't already in the database, should 
LazyLibrarian add the author and list all their books in the database.


# Notifications
For all the notifiers, Notify on Snatch sends a message whenever a book/magazine is sent to one of the
downloaders. Notify on Download sends a message when a snatched book/magazine has been successfully
downloaded and added to the library. Some notifiers have the ability to send a test message to check the notifications work. For notifiers that can send to multiple devices, the test message will return a list of valid device IDs.
##Enable Twitter Notifications
* Notify on Snatch
* Notify on Download
* Request Authorisation
* Twitter Key
* Verify Key
* Test Twitter

## Enable Boxcar Notifications
* Notify on Snatch
* Notify on Download
* Boxcar Token

## Enable Pushbullet Notifications
* Notify on Snatch
* Notify on Download
* Pushbullet API
* Device ID
* Test Pushbullet

## Enable Pushover Notifications
* Notify on Snatch
* Notify on Download
* Pushover API
* Keys
* Device
* Priority
* Test Pushover

## Enable AndroidPN
* Notify on Snatch
* Notify on Download
* Broadcast
* AndroidPN Notification URL
* Username
* Test AndroidPN

## Enable NotifyMyAndroid
* Notify on Snatch
* Notify on Download
* API key
* Priority
* Test NMA

## Enable Email Notification
* Notify on Snatch
* Notify on Download
* Email From address
* Email To address
* SMTP Server address
* SMTP user and password
* SMTP port
* Use SSL
* Use TLS
* Test Email

# Categories
You only need to change these settings if auto-detection fails or returns incorrect values. If you make any alterations, tick the lock button to prevent reloading values from the provider. Settings are reloaded according to the main cache expiry setting, or whenever the provider host name changes. To force a reload, edit the provider host name, save, then put the provider host name back. On next book search the values will be reloaded from the provider. Many sites do not correctly report their capabilities to us. Most newznab sites support book search but don't say so, but we try anyway. Most nzedb servers do not support book search, so we don't try on those. If you get a message in the logs saying "unknown parameter" or "incorrect parameter" or "unknown function" it's probably because that provider can't do a book search so edit this field and leave it blank. Do not blank the category numbers for books or magazines as these are also used in some general searches. There is no specific magazine search in either type of provider yet, so leave this blank for now.  
## For each provider
* Tick box to lock settings - prevents reloading on cache expiry time
* General search  - normally just "search"
* Extended search - normally "1"
* Book search - normally "book" on newznab, sometimes "books" on nzedb, most nzedb leave blank as no specific book search on these providers.
* Magazine search - normally blank, no specific magazine search available yet
* Book categories - varies from provider to provider, 7000 range for newznab, 8000 range for nzedb
* Magazine categories - varies, usually a sub-category of books

# Filters
## Book Reject List
Comma separated list of words to reject:
Search results with any of these words in the title will be ignored
Default: audiobook, mp3
When the downloaders return a list of results, you can filter out ones you don't want using this list. Works by looking for rejected words in the titles returned by the downloaders. Will not reject words that are in the title you asked for, or in the authors name. 
## Magazine Reject Lists
Each magazine has it's own reject list. Useful where magazine titles are subsets of another title, or where there are international variants of a magazine. Default is blank as most magazines don't need any filtering, just the name.   
Example 1:  
You want to download "Edge" The downloaders return...  
Edge TruePDF-July 2016  
Pacific Edge-April June 2016  
Living Edge TruePDF-May 2016  
In the reject list for Edge you would put Pacific, Living  to prevent these being grabbed  
Example 2:  
You want to download GQ  The downloaders return...  
GQ May 2016  
GQ India May 2016  
GQ USA May 2016  
British GQ May 2016  
In the reject list you would put India, USA, British  
  
If you want to download GQ India, or GQ USA, just put that as the title, no reject list needed.  
  
If you know in advance which words you want to reject, you can pass them as part of the magazine name when you first add it on the "Magazines" page.  Separate title and reject list by a tilde character. To add a new magazine including a reject list, for example 1 above you would put  
Edge ~ Pacific, Living  
into the box marked "Magazine Title" on the top right of the page, and hit the "+ Magazine" button.
 
