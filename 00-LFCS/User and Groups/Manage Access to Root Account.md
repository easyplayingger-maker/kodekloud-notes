sudo -i oder --login :login as root with user password
logout
su -  oder su -l : login with sudo password aber nur wenn nicht locked auf dem system. wenn man das unlocken will : sudo passwd root wenn noch kein pw vorloegt. zum unlocken sudo passwd --unlock. dann geht auch su -

password based login zum root account erzeugen: 
sudo -passwd --lock root

