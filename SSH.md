1. Generate a key pair (You can skip this stage if you already have a key pair):  
`ssh-keygen -t dsa -b 2048`  
-t: key type (rsa1, dsa, rsa)  
-b: bitlength of the key pair (the more, the merrier)<br><br>
2. Copy your **public** key to the remote machine  
`cat ~/.ssh/id_dsa.pub | ssh user@remote.machine.com 'cat >> .ssh/authorized_keys'`  
or  
`ssh-copy-id user@remote.machine.com -p port`<br><br>
3. Set SSH agent so that you don't have to enter your passphrase every single time you log in:<br><br> 
Create these aliases for convenience on your machine:  
``alias agent='rm -f "$HOME"/.ssh/`hostname`.agent ; ssh-agent -t 86400 | grep -v echo > "$HOME"/.ssh/`hostname`.agent ; source "$HOME"/.ssh/`hostname`.agent ; ssh-add'``<br><br>
``alias sshagent='if [ -e "$HOME"/.ssh/`hostname`.agent ]; then source "$HOME"/.ssh/`hostname`.agent ; fi'``<br><br>
Run 'agent' once on your machine, and 'sshagent' for every shell instance<br><br>
You can modify the -t flag in `ssh-agent -t 86400` to adjust the time needed to reenter your passphrase (in seconds)<br><br>
4. To prevent password login to root, add the following to /etc/ssh/sshd_config on the server:  
`PermitRootLogin prohibit-password`<br><br>
5. To prevent login to a user, add the following to /etc/ssh/sshd_config on the server:  
`PasswordAuthentication no`