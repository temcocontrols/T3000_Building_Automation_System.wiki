To use your Github account on a Windows machine, you'll need to generate a new RSA key. You'll also need the following tools installed:    

* msysgit    
* TortoiseGit    

1) Generate a new RSA key    

RSA is an asymmetric encryption algorithm used to authenticate users without using passwords. It's used instead of passwords simply because it provides a mechanism for verifying who you are without giving the other end of the connection information they can use to impersonate you.   

An RSA key consists of two halves: a public key and private key. You give your public key to other sites, which allows them to verify (using a lot of math) that you are the owner of your private key. You must keep your private key private.    

Since a private key can theoretically be stolen, it's encrypted with a password (in RSA terms, a "passphrase"). So you need to make sure you both keep the private key in a safe place and remember the passphrase it's encrypted with.    

To generate a new RSA key, you'll need to use a tool called Puttygen. It's installed along with TortoiseGit, and you may be able to find it in your start menu:    
![sshkey1startmenu.jpg](http://imageshack.us/a/img547/6940/sshkey1startmenu.jpg)

2) Once it is running, you will be presented with following screen:    
![sshkey2puttykeygen.jpg](http://imageshack.us/a/img5/4881/sshkey2puttykeygen.jpg)

Change the number in the lower-right hand corner, labeled with Number of bits in a generated key, to 4096. This is the current acceptable length for RSA keys. Once this is done, hit the Generate button.    

3) Following screen appears. As indicated in the screen, you are supposed to move mouse over blank area of the screen till progress bar reaches its 100 percent value.     
![sshkey3generate.jpg](http://imageshack.us/a/img826/4058/sshkey3generate.jpg)

The Puttygen program does not use Window’s built-in cryptographically secure random number source. So, this is the fallback option to obtain entropy.     

4) 