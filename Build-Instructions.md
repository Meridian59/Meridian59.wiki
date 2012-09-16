h1. Build Instructions

h3. Getting the source

So first things first, lets get a copy of the source.  You can download it from:
https://github.com/Meridian59/Meridian59/zipball/master

Now that you've got it, extract it somewhere.

> _You can also use a git client, but unless you're planning on trying to push something to the branch, this is enough to get started._

You'll want to create the folders you need for the destination files to drop into.

If you used c:\m59src\ as the directory to extract the source into, you'll need to create:
<pre>
c:\m59src\run\server\loadkod
c:\m59src\run\server\rsc
c:\m59src\run\server\savegame
c:\m59src\run\server\memmap
c:\m59src\run\server\channel
</pre>

h3. The Build Environment

Once you've got the source, you'll want to get a copy of Visual Studio:

Visual Studio 2008 Express Edition:
http://www.microsoft.com/en-us/download/details.aspx?id=6506

Visual Studio 2012 Express Edition:
http://www.microsoft.com/visualstudio/eng/downloads
(Go down to Visual Studio Express 2012 for Windows Desktop, click the Plus and click "Install now")

Download now produces an ISO of the install CD which isn't bad either.  Eventually you will be prompted to register, you'll need to do this to keep the software working past the 29 day eval.  It's free, you just have to sign in a windows live account.

(Additional Resource: http://social.msdn.microsoft.com/Forums/da-dk/Vsexpressinstall/threads) 

h3. Environment Shell

Once you've installed I recommend creating a build environment batch file.

If you installed visual studio in c:\VS2012\

You'll want to create a shortcut that has the target of *CMD /k "c:\VS2012\Common7\Tools\vsvars32.bat"*
And you can set it to start in the directory you extracted meridian in (eg: *c:\m59src\*)

I named mine VS2012 CMD (Meridian)

What this does is make sure you have all the path and environment variables you need to successfully build a project.

To test this, open up the command shell you just created and execute:

<pre>nmake Bsprocket</pre>

You should get output something like:

<pre>c:\m59src>nmake Bsprocket

Microsoft (R) Program Maintenance Utility Version 11.00.50727.1
Copyright (C) Microsoft Corporation.  All rights reserved.

Making in .\sprocket
sprocket.c
   Creating library debug\sprocket.lib and object debug\sprocket.exp
        1 file(s) copied.
</pre>

Hurray!  We built our first target.

Now that you've completed one target, we want to actually get blackserv running.

You can just nmake the individual targets that will actually compile, or you can download the modified makefile (http://redmine.daenks.org/attachments/download/3/makefile) that resolves the issue.  

The command below will build all the components that currently build with no modifications.

<pre>
nmake Bserver Bcompiler Bdiff Bdeco Bmakebgf Bsprocket Butil Bupdater Bbbgun
</pre>

You'll notice, this excludes the client and Bkod (the resource files necessary for the server to do anything useful.)

Once you've built those components, you should be able to copy the dlls from the c:\m59src\run\localclient\ directory into the c:\m59src\run\server directory.  (You will probably need to, though loadkod seems to handle sprocket.dll for you.)

After that, you should now be able to start blakserv.exe.

Without Bkod, you will get a slew of errors regarding resources, this is an open issue.