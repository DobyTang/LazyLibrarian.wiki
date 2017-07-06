
## "You must install pyOpenSSL to use HTTPS"
Installing pyOpenSSL on it's own _may_ not be enough. You may also need to install pycrypto, pyasn1, ndg-httpsclient. Seems some installations automatically pull these in when you install pyOpenSSL and some don't.

## "SSL: SSLV3_ALERT_HANDSHAKE_FAILURE" when trying to load bookstrap themes
The server you are trying to reach requires (SNI) Server Name Indication and will cause a handshake failure if the client is not using this SNI extension.. Support for SNI was only added with python 2.7.9

You may need to upgrade to a more recent version of python 2.7, and also make sure you have the additional modules mentioned in the previous answer (pycrypto, pyasn1, ndg-httpsclient)

Note that lazylibrarian at present _does not work_ under python 3