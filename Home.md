Welcome to the duckyRAT wiki!  Please use this code responsibly.  I am not liable for any harm or damage this script may cause to a computer.  This is for educational purposes only.

This is where I'll actually explain how to use this payload.
# So what does it do?
This is a collection of scripts used to put a RAT (Remove-Administration Tool) on a victim's computer in order to run malicious commands.  You can run any commands you want on all of the connected computers at the same time.

# SETUP TUTORIAL:
## Step 1: Getting the Requirements
Here is a list of all the required elements to getting this payload to work:
- AutoIt: https://www.autoitscript.com/site/autoit/downloads/
- USB Rubber Ducky: https://hakshop.com/products/usb-rubber-ducky-deluxe
- Web Server to display CMD commands and/or "no"

## Step 2: Web Server
First, setup a Web Server or use an existing one and make an HTML file on it.
In the file, type:

`<body>no</body>`

Upload the file to the server and try to access the page, you should see something like this upon loading it:

![](https://i.gyazo.com/6db1e35e3c67d018d47d89b5a46e19fa.png)

Now, use this link in the AutoIt Script.

## Step 3: Writing the AutoIt Script
Open up your AutoIt SciTE editor and paste the AutoIt code into it like so:
![](https://i.gyazo.com/a2553e932734f7d208f00f7630361d8a.png)

Be sure to paste in the link to your Web Server!
After saving your script, right-click on the file and press "Compile Script (x64)"
Your newly made EXE file should be in the same directory as the script.
You can use programs to change the icon of your EXE file to make it look more legit.

![](https://i.gyazo.com/7e5908cb6a40b3e5de48460a9de5fb6d.png)

## Step 4: Uploading the Script and Getting the Download Link
Upload your EXE file to a file sharing website such as https://www.mediafire.com.

![](https://i.gyazo.com/d1c232ae37dfbfc3bcb5e773c94f530d.png)

Right-click on the green download button and press "Copy Link Address"
Save the link somewhere you can get back to for when we need it.

## Step 5: Writing the DuckyScript
Copy the Ducky code into any text editor but replace the "LINK TO COMPILED AUTOIT EXE FILE" with the download link we copied earlier.
Also be sure to replace "NAME OF YOUR COMPILED EXE FILE" with the filename of your compiled AutoIt Script without the .exe after it.

Put the Ducky Script on your Rubber Ducky and eject it from your PC.

## Step 6: Use
Congratulations, now you can use your RAT!  Plug your Rubber Ducky into the victim's computer and unplug once the CMD prompt disappears.  The RAT is now installed on the victim' computer.
REMEMBER: This doesn't run the RAT on the victim until they restart or logoff and on their computer because it is in the startup folder.
ALSO REMEMBER: This will only work on Windows computers.

### Running Commands on Victims
Running commands on victims is easy!  Open up your HTML file containing the "no" text.  Replace the "no" part with the CMD command you wish to run.  Upload the file and the command will run on any computer running your RAT.

BE SURE TO CHANGE IT BACK TO "no" AFTER A FEW SECONDS OR THE COMMAND WILL CONTINUOUSLY RUN ON VICTIMS' COMPUTERS!