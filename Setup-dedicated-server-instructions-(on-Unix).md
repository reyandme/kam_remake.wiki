Download the zip directly on to the server
Code:
```Shell
wget http://www.kamremake.com/wp-content/plugins/download-monitor/download.php?id=kam_remake_server_r5547.zip&mirror=0
```

Change the revision number for newer versions

Unzip it
Code:
```Shell
unzip download.php?id=kam_remake_server_r5547.zip
```

If you don't have unzip, just install it by: sudo apt-get install unzip

Give the rights
Code:
```Shell
chmod +x KaM_Remake_Server_x86_64
```

This is for the 64 bit version

Then run it
Code:
```Shell
./KaM_Remake_Server_x86_64
```

And then it works, strange... alternativly you can remove the zip by
Code:
```Shell
rm download.php?id=kam_remake_server_r5547.zip
```

To tell a full story
Run it:
Code:
```Shell
./KaM_Remake_Server_x86_64
```

Stop it:
Code:
```Shell
Ctrl +C
```

To run it in the background (start server in SSH session):
Code:
```Shell
nohup ./KaM_Remake_Server_x86_64 > log.out 2> log.err < /dev/null &
```

Stop it (nohup):
Code:
```Shell
ps aux | grep KaM
```

Get the ps (process id) in the second column

Code:
```Shell
kill xxxxx
```

(c) Rolly from Discord