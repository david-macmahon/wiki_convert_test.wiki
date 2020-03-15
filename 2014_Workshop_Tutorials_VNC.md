## Log into the server

### Linux/Mac

1.  Connect to the network "casper"
2.  **\>\>\> ssh simech1**
3.  Log in with given username/password

### Windows

1.  Download PUTTY
2.  Connect to the network "casper"
3.  Open PUTTY and enter "simech1" in the "HOST Name" field, click
    "OPEN" button
4.  Log in with given username/password


\== Start your own VNC session on the server ==

1.  After you logged into simech1, type
    **\>\>\> vncserver -geometry 1280x725**
    `  `
    `   (or just `**`>>>`` ``vncserver`**` )`
    `  `

You might need to change the number to fit the resolution of your laptop
monitor (more on this later).

</li>

<li>

If nothing goes wrong, you should see something like this:

> ![<File:startingvncsession.png>](startingvncsession.png
> "File:startingvncsession.png")

</li>

<li>

Pay attention to the number 18 in "New 'simech1:18 (casper)' desktop is
simech1:18". This is the ID of the session you just created. Since in
this case you are sharing an account with other people, you should try
to remember which sessions are yours to avoid confusion.

</li>

</ol>


\== Getting VNC Viewer ==

### Linux/Mac

1.  Download and install a VNC viewer software (RealVNC, TightVNC, etc.)
2.  Open a terminal and type
    **\>\>\> vncviewer**
    `         `
    ` (or something like that)`
    `    `

</li>

</ol>

### Windows

1.  Download and install a VNC viewer software (RealVNC, TightVNC, etc.)
2.  Open PUTTY, enter "simech1" in the "host" field,
    You might actually want to save the current configuration so you
    don't have to enter the same information everytime. To do this,
3.  Type "simech1" (or any other name you like) into "Saved sessions"
    field, and click the "Save" button.
    `         `
    ` `[`(see`` ``a`` ``screenshot``
    ``here)`](Media:putty_basic.png "wikilink")` `
4.  In the future, you can select your saved sessions and click "Load"
    to load the saved configuration

</li>

<li>

Expand "SSH" on the menu on the left side and click on the "X11" item,
check the "Enable X11 forwarding" box [(see a screenshot
here)](Media:_putty_x11.png "wikilink")

</li>

<li>

Click on the , and enter "59XX" and "*hostname*:59XX" and click "Add"
(XX is your VNC session ID) [(see a screenshot
here)](Media:_putty_tunnels.png "wikilink")

</li>

<li>

Go back to the main page by clicking "Session" on the menu, and save
your configuration

</li>

<li>

Make sure all the configurations are loaded, click "Open" and log in
using given username/password

</li>

<li>

Open the VNC viewer you installed, type "localhost:59XX" into the "VNC
server" field

</li>

</ol>


\== Using VNC Viewer ==

1.  Open your VNC viewer
    (If you are using Windows OS, first you'll need to log in via SSH
    with the correct tunneling configuration usinsg PUTTY)

</li>

<li>

In the popped up window, type

**simech1: 59*18***

</ol>

in the "VNC server" field and enter the given VNC password and press the
ENTER key.

(Note the number "18" is the ID of your VNC session)

</ol>

</li>

<li>

You should see a window opened up displaying the VNC desktop

You may not be happy with the resolution of your VNC desktop, in which
case you might want to
kill

`         your session and start another session with different "-geometry" parameter (see next session for details) `

</ol>

</li>

</ol>


\== Using VNC (tips and other stuff) ==

1.  You can close the VNC viewer window anytime, your session will still
    be running on the server
2.  To kill a VNC session, log in to simech1 and type
    **\>\>\> vncserver -kill :*YOUR_VNC_SESSION_ID***
    [(See screenshot here)](Media:killvncserssion.png "wikilink")

</li>

<li>

You probably want to kill your session after you are done using it

</li>

<li>

Be careful with "vncserver -kill" because you don't want to accidentally
kill other people's session

</li>

<li>

To check the current vnc sessions currently running on the machine, open
a terminal and type

'''\>\>\> ps aux | grep vnc '''

</ol>

</li>

<li>

To check the current vnc sessions opened by the account you are using
("casper" in this case), type

**\>\>\> ps aux | grep vnc | grep *casper***

</ol>

</li>

</ol>