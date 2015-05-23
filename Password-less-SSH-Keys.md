Password-less SSH-KEYs
======================

SSH stands for Secure Shell. In order to connect from one server to another server over a network, authentication is required. Normally this authentication would be a password, but a one time ssh-key "password" can be generated on your machine and stored on the remote server to give you "password-less" authenticated access from your machine to the server. To generate and store this ssh-key, follow the steps below:

**Step 1:** Generate the ssh-key on your machine (On a mac server or laptop. I'm not sure how to set up ssh-key's on windows machines.):

    cd ~/.ssh
    ssh-keygen -t dsa

Leave the passphrase blank. `ssh-keygen -t dsa` will create in your _~/.ssh_ directory:

- id_dsa - this contains your private key, to be kept secret
- id_dsa.pub - this contains your public key that you give to remote machines

You should only do the above step once, i.e. you use the same public key for all remote machines.

**Step 2:** Copy your public key from your workstation into the _~/.ssh_ folder of the remote machine:


	scp   ~/.ssh/id_dsa.pub  username@ip_address:~/.ssh/id_dsa.pub.W

> Note the .W at the end of the scp command. If you do not append the .W to the end of the file name, you could overwrite that server's private ssh-key.

**Step 3:** Login to the remote server and append your copied public ssh-key to that server's authorized\_keys file:

	ssh username@ip_address
	cat   ~/.ssh/id_dsa.pub.W   >>   ~/.ssh/authorized_keys
	rm   ~/.ssh/id_dsa.pub.W