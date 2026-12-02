
![[Pasted image 20261201112939.png]]
 
```bash

/ #root
/bin #essential user commands
/sbin #system binaries System Admin commands
/lib #shared libraries and kernel modules. haben .so extension.
/usr #user applications and system resources
/opt #thirs party und optionalen kram
/boot #boot loader GRUb
/mnt #temporary file systems
/srv #Service data directories
/var #variable runtime like logs
/dev #hardware access
/proc #virtual files showing kernel state

ls *.txt #alle txt files
ls log.* #alle log.xxxxxxxxxxx files
ls *x* #alle mit x
ls file? #? ist platzghlater für EIN Zeichen
ls -i #zeigt den inode des files mit an

ls file[12] #files mit am ende 1 oder 2
ls file[1-4] #files mit am ende 1 bis 4 am Ende
ls [abc]* #files a oder b oder c am anfang
ls [!ab]* #files die NICHT mit a oder b beginnen
ls [0-9]* #files 0-9 am anfang 
ls [a-z]* #files a-z am anfang 

ls [[:digit]] #files beginnend mit Zahl
ls [![:upper]] #files beginnend mit kleinem Buchstaben

ls *.{log,txt} #files mit log oder txt endung

ls .* #alle hidden files
ls -a #s.o.
ls -alh #h ist human readable file size


 







 








