
## "You must install pyOpenSSL to use HTTPS"
Installing pyOpenSSL on it's own _may_ not be enough. You may also need to install pycrypto, pyasn1, ndg-httpsclient. Seems some installations automatically pull these in when you install pyOpenSSL and some don't.

## "SSL: SSLV3_ALERT_HANDSHAKE_FAILURE" when trying to load bookstrap themes
The server you are trying to reach requires (SNI) Server Name Indication and will cause a handshake failure if the client is not using this SNI extension.. Support for SNI was only added with python 2.7.9

You may need to upgrade to a more recent version of python 2.7, and also make sure you have the additional modules mentioned in the previous answer (pycrypto, pyasn1, ndg-httpsclient)

## MAC
Many mac installations of python include an old version of TLS which is no longer supported by git (and pip and lots of other websites). This will stop lazylibrarian upgrading as we can't talk to git. 
LazyLibrarian will report the ssl and tls versions in the startup log, and in the config/system info popup. 
The problem is described here https://news.ycombinator.com/item?id=13539034 with some suggested workarounds. If someone with a mac has got it working, maybe they could edit this wiki page to include instructions...

## Note
GoodReads has issued a notice that at some future date they will enforce https only access to their api, and at that point lazylibrarian will not be able to use their service without these libraries. 