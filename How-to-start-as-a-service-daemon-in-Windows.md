1. download https://nssm.cc/download

2. After you download NSSM, right click on NSSM.exe -> Properties -> UNBLOCK. 

_NOTE_:  SOME A/V software will flag NSSM.exe is a virus.  ENSURE to add NSSM.exe to your exclusion list. 

3.  Put nssm.exe in c:\windows\system32 (or put NSSM in a root folder (ex: c:\nssm\nssm.exe) and add that to your PATH)

4.  Start a command prompt (elevated/admin privileges)

type:  

```
nssm install lazylibrarian
```

5.  change the following settings:

![lazylibrarian_service](https://user-images.githubusercontent.com/8906637/29867867-c5e4e1f8-8d31-11e7-9784-4a3f9845ae4a.PNG)

6.  Go to services (Start -> Run -> services.msc) change lazylibrarian to automatic. 

Profit:

![lazylibrarian_service2](https://user-images.githubusercontent.com/8906637/29867992-2ece71c0-8d32-11e7-8366-ecd477a5c389.PNG)

(Thanks to https://github.com/seanvree for the instructions)
