This is an old Wiki referring to TortoiseGit workflow. The Github Desktop client is now the preferred method. 

To use your Github account on a Windows machine, you'll need to generate a new RSA key. You'll also need the following tools installed:    

* [msysgit](https://github.com/temcocontrols/T3000_Building_Automation_System/wiki/Installation-of-msysgit)    
* [TortoiseGit](https://github.com/temcocontrols/T3000_Building_Automation_System/wiki/Installation-of-TortoiseGit)    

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

4) Following screen appears.    
![sshkey4passphrase.jpg](http://imageshack.us/a/img515/9070/sshkey4passphrase.jpg)    

Do not close this window until the end.    
Enter your chosen passphrase into both the ‘Key passphrase’ and ‘Confirm passphrase’ box.     
Then, click Save private key and save it somewhere safe.     
Don't close the window yet. You'll need all of the text in the Public key for pasting... box for the next step.     

5) Give your public key to github.     

Open web browser. Log in to your github account. In the top right corner click your username.    
![sshkey5githublogin.jpg](http://imageshack.us/a/img32/8353/sshkey5githublogin.jpg)    

6) From the screen that appears, click on ‘Edit your profile’.    
![sshkey6editprofile.jpg](http://imageshack.us/a/img805/6596/sshkey6editprofile.jpg)    

7) Then from the menu on left, click ‘SSH Keys’.
![sshkey7clicksshkeys.jpg](http://imageshack.us/a/img19/7747/sshkey7clicksshkeys.jpg)    

8) Click on the button ‘Add SSH Key’.    
![sshkey8addsshkey.jpg](http://imageshack.us/a/img826/5599/sshkey8addsshkey.jpg)    

9) Go back to Puttygen window and copy text as shown below. Right click -> Select All would be a good option.    
![sshkey9copysshkey.jpg](http://imageshack.us/a/img850/5357/sshkey9copysshkey.jpg)    

10) Paste copied text in the textbox labeled Key. Also, enter a Title.     
![sshkey10pastesshkey.jpg](http://imageshack.us/a/img248/8268/sshkey10pastesshkey.jpg)

Finally click ‘Add Key’.    
That’s it. Make sure to keep your private key somewhere safe. And do not forget your passphrase.     

***   
Quick Links:   
[Working with T3000 Building Automation System](https://github.com/temcocontrols/T3000_Building_Automation_System/wiki/Working-with-T3000-Building-Automation-System)       
[Wiki Home](https://github.com/temcocontrols/T3000_Building_Automation_System/wiki)    
[Introduction to T3000 project](https://github.com/temcocontrols/T3000_Building_Automation_System#t3000-building-automation-system)    
***    