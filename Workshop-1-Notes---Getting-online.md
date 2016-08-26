## Week 1 - Server

##### Setting up your server

* Create a new account on [Digital Ocean](https://digitalocean.com).

On the top right, click 'Create Droplet'.

# insert image

CHOOSE AN IMAGE - On the following page, select Ubuntu as a disk image. This is the Operating System which will run on your machine.

# insert image

CHOOSE AN APP - Click on 'One-Click Apps', just above the disk images. On the one click apps, select "Node 4.4.5". This is the framework that will be installed on our machine.

# insert image

CHOOSE A SIZE - Click on the payment plan you wish to use. The cheapest is more than enough, and will be covered for 10 months by the [GitHub student developer pack](https://education.github.com/pack).

# insert image


CHOOSE A DATACENTER REGION - Click on Bangalore. We're choosing the datacenter that is closest to us so that our connection speed is the fastest.

# insert image



Finally, click on 'CREATE' and your droplet will be created! You will receive an email from DigitalOcean with your server IP address and your credentials. The next step is to log in to our fresh server and change our password



---
* Logging in to our server (OSX)

Open the Terminal, by pressing CMD+SPACE and typing "Terminal".

On the first line, type `ssh root@XXX.XX.XX.XXX`, replacing all those Xes by your server's IP address.

# insert image

The first time you connect, a warning message will display. Type 'yes' and press Enter.

# insert image

Enter the password you received in your Digital Ocean e-mail (it's normal if no characters appear in the Terminal as you type, it is a standard security measure).

# insert image


You are now remotely connected to your server! The last thing we need to do is to change that password. Enter the current password (the one from the Digital Ocean e-mail), then your new password. **Make that password as elaborate as possible, using multiple words, numbers, uppercase and lowercase. These kind of servers are a prime target for hackers.**

Now that we have access to our server, we can start uploading our files!
---
* Uploading your files via FTP (OSX and Windows)

Start by downloading [CyberDuck](https://cyberduck.io). CyberDuck is an FTP (File Transfer Protocol) client. It will allow us to upload and download files to our newly created droplet.

Once CyberDuck is downloaded, install it (Windows) and open it by double-clicking on it.

On the top right, click on "Open Connection".

# insert image

Then, select 'SFTP (SSH File Transfer Protocol)' in the first dropdown menu.

Enter the server IP address, which you can find on your DigitalOcean homepage. 

Enter 'root' as Username and the new password you created when you connected to your server over SSH (using Terminal or PuTTY).

# insert image


Click 'Connect'. You should see the progress at the bottom of the CyberDuck window. At some point, you will be ask to verify the identity of the server you're connecting to. Click 'OK'.

# insert image

Once successfully connected, you should see... nothing (we haven't uploaded anything yet!).

*** protip: for less hassle, add your server to the bookmarks, by clicking Bookmark > New Bookmark. Enter a nickname for your server, and close the window. Next time you open CyberDuck, you can just click select that bookmark in the Quick Connect dropdown menu! ***


# insert image for bookmark

Drag and drop the files you want to upload onto the CyberDuck window. Whenever you're uploading files that are already present, you will need to confirm/infirm the overwrite.

# insert image for upload

double


---

* Starting your server (for the very first time!)

Log back into your server using either Terminal (OSX) or Windows (PuTTY). Once connected, type

`ls`

This command lists the folders and files present in the current directory. Let's double-check that our server script and our HTML/CSS/JS files we have uploaded via CyberDuck are there.

Now, we should already have node installed on that machine, since we asked Digital Ocean to do so when we created our droplet. All we need are the node modules that will allow us to run our server (whatever we listed as `require` at the top of our server script -in that case, let's install `servi`).

`npm install servi`

This is what you should see once the install is successfully completed:

# insert image


Ok, now let's start our server!

`node server.js`


You should see a console message confirming on which port we've started our server.

# insert image


Now, if we open our browser, type in our IP address, followed by our port number, we should land on our page!

# insert image



Beautiful. The last problem is that, ***if we close our ssh session, we also stop our server from running :(***
To fix that, let's install a node module called [forever](https://www.npmjs.com/package/forever). Start by killing the current process (our server.js running) with CTRL+C

In our ssh session (whether in Terminal or PuTTY), let's install it by typing:

`npm install forever -g` (-g stands for "general")

# insert image

Now, we can just type the following:

`forever start server.js`


And now your server script will run indefinitely! You can close your ssh session and still access your website!
