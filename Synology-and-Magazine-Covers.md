# This is a workaround for Magazine Covers on Synology NAS
### Possibly applies to other systems with old or broken ghostscript or imagemagick
 
It assumes your LazyLibrarian installation is in /volume1/@appstore/LazyLibrarian
If not, you will need to adjust the path in step 2

1. ssh into your NAS

2. Switch to your LazyLibrarian installation directory  
     cd /volume1/@appstore/LazyLibrarian

3. Download  a new version of GhostScript from here - 9.18 was the latest version at the time of writing this wiki entry, you can use a later version if one is available  
     wget https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs918/ghostscript-9.18-linux-x86_64.tgz

4. Unpack the archive  
     tar -xvf ghostscript-9.18-linux-x86_64.tgz

5. Move the new ghostscript into the LazyLibrarian directory and change the name to gs  
     mv ghostscript-9.18-linux-x86_64/gs-918-linux_x86_64    gs

6. Delete the unwanted files  
     rm -rf ghostscript-9.18-linux-x86_64*

7. Put /volume1/@appstore/LazyLibrarian/gsconvert.py  
      in the config setting for "Conversion Program"

That way we don't disturb any of the other software on Synology that
might want a different version of gs, we use our own private copy.
