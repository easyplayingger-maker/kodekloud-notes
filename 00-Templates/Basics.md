# Thema: 
 💻 Wichtige Befehle (Copy-Paste)
 
```bash

alias ll='ls -l' #To make them permanent, add them to your `~/.bashrc` file.

pwd

whoami

touch

wc -l

date +%F

username="student"
echo $username > /home/student/output7b.txt $name #gibt variableninhalt aus

command line substitution:
echo "Today is $(date)" > /home/student/today.txt
touch /home/student/file_$(date +%F)

su :im namen von handeln
sudo !! #vorherigen befehl als sudo
!! #repeats the previous command in Bash

ls --help 

apropos director #all man pages with director in the name
	wenn fehlermelduung: sudo mandb
apropos -s 1,8 director #sections 1 und 8 nur da dort die commands drin stecken!

hostnamectl (1)      - Control the system hostname

man man 















