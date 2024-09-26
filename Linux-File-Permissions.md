# Basic file permissions
This document goes over basic commands used to manage files, file permissions and groups.

## Commands
> [!NOTE]
> Most of the commands need root access so running `sudo su` or `sudo -i` is recommended

`useradd <new_user>`
- `useradd` is used to add a new user to your system.
- The `<new_user>` part is the name you will give to the new user.

`passwd <user>`
- `passwd` is used to change the password of a currently existing user.
- The `<user>` portion is filled in with the username of a currently existing user. If you do not specify any user it will let you change the password of the user you are currently logged on to.

`groupadd <new_group>`
- `groupadd` allows you to make a new group in your system.
- The `<new_group>` portion is replaced with the name of your new group.

`usermod -aG <group> <user>`
- `usermod` allows you to modify the groups that a user is in.
- `-aG` tells usermod what to do with the provided user. The `a` is for append and the `G` is an additional clause that tells the command to append to groups. This command will not remove a user from a group they are already in. You can add multiple groups at the same time by listing them with a comma. (I.E: usermod -aG group1,group2 <user>)
- `<user> specifies the user you are adding the groups too.

`mkdir /<new_directory>`
- `mkdir` makes a new directory
- `/<new_directory> will be the name of your new directory. The slash is important since it determines where the new directory is generated. If left empty it will just generate the directory in the directory you are currently in.

`su - <user>`
- This command allows the root user to pretend to be any of the other users in the system just by specifying their name in the `<user>` portion of the command.

`echo "<text>" > <filename>.txt`
- `echo` is a command that allows you to display text or a string in the command line. If the text you want to display is more than one word you will need to use double quotes around your text (I.E: echo "cool string")
- By using the `>` symbol you can now print that text to another document. Using one greater-than symbol will overwrite whatever is in the text file. By using two of them `>>` you will append to the text file rather than overwrite.
- `*.txt` is the file that you want to write to. If you try and write to a file that doesn't exist, a new file will be made in the specified directory with the file name you put. This can be anything that you want it to be. This can also be the full file path to that text file. (I.E: /etc/hosts/<filename>.txt) 

`chgrp <group> <file or file_path>`
- `chgrp` will change the group that a file or directory is assigned too. If a directory is changed, anything in that directory will also be changed and given the new group. 

`chmod`
- `chmod` allows you to modify the read, write, and execute permissions that other users have over a file or directory.
- The first modifier you can choose is what permissions you want to change. Every file in linux has three different RWX permission sets. The first set is the creators permissions. In this command it is marked as `d`. The second set is the groups permissions and is marked as `g`. The third set controls how every other user on the system can interact with the file. It is marked with an `o`. 
- The second modifier is a `+` or a `-`. This will tell the command if you are adding or subtracting permissions.
- The third modifier is an `r`, `w`, and/or `x`. These are your read, write, and execute modifiers. You can use any combination of these letters as long as they are in order.
- The last thing you need is the file, file path, or directory you want to change the permissions of.
- chmod example:
  - `chmod o-rwx /accounting`
- There is a way to combine multiple changes at once or use a form of binary in exchange for the letters, but I don't have enough command line knowledge to comfortably write about it.

