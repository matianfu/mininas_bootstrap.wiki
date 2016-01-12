```
[global]
  workgroup = WORKGROUP
  netbios name = LEWIS
  server string = %h server (Samba, Ubuntu)
  dns proxy = no
  log file = /var/log/samba/log.%m
  max log size = 1000
  syslog = 0
  panic action = /usr/share/samba/panic-action %d
  server role = standalone server

  passdb backend = tdbsam
  obey pam restrictions = yes
  unix password sync = yes
  passwd program = /usr/bin/passwd %u
  passwd chat = *Enter\snew\s*\spassword:* %n\n *Retype\snew\s*\spassword:* %n\n *password\supdated\ssuccessfully* .
  pam password change = yes

  map to guest = never
  security = user
  guest account = nobody
  browseable = yes

[homes]
  comment = Home Directory
  browseable = no
  read only = no
  create mask = 0775
  directory mask = 0775
  valid users = %S

[world-rw-without-guest]
  comment = nothing
  path = /mnt/winsun/smbshare001
  available = yes
  force user = admin
  force group = smbshare001

  write list = +users

[group-rw-other-ro-without-guest]
  comment = nothing
  path = /mnt/winsun/smbshare003
  available = yes
  force user = admin
  force group = smbshare003

  write list = +smbshare003
  valid users = +users

[group-rw-group-ro]
  comment = nothing
  path = /mnt/winsun/smbshare004
  available = yes
  force user = admin
  force group = smbshare004

  write list = +smbshare004
  valid users = +smbshare004 +smbshare004ro
```