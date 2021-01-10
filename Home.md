# Welcome to Vortex
Vortex is a C# cheat loader that can be used for any game that uses dll based cheats. Vortex is pretty simple and the code isnt complicated so beginners could understand and learn from it.

# Useful stuff
## How to install
1. Download the file
2. Unzip
3. Change the links and text in settings.cs
4. Change the logo
5. Change the icon
6. Install mybb on your website (if you don't have one)
7. Change the login information in check.php
8. Add a new column named hwid that is a varchar with a max limit of 255 to mybb_users
9. Have fun 😄
## FAQ
### Q: I can't open the loader.
A: Make sure all metro dll files are in the same location as the exe! or install Costura Fody

### Q: CSGO crashes after injection or wont inject?
A: Make sure dll's are not protected by vmprotect! VMPROTECT IS USELESS! Vmprotect does change the signature when putting it in sigbench but it is just getting sig of dll but when you inject vmprotect doesnt protect anything but instead gets removed so your original dll sig (before you vmprotected it) is what is being scanned! (Note: This is only confirmed for old version of vmprotect v2.x.x)

### Q: Getting a error such as this? https://i.imgur.com/YOVCxdr.png
A: This is most commonly due to error connecting to server and has NOTHING to do with your incorrect login. This issue is most commonly found when using blazing fast or some kind of anti ddos solution (Tested that it does work with cloudflare).

### Q: Login incorrect!
A: Read Sql login is incorrect below to fix.

### Q: Sql login is incorrect?
A: This is one of those common issues mainly for people using cpanel which auto generates your password. In order to fix it, simply make sure that your password does NOT contrain any symbols!

### Q: Is this a cheat for Counter Strike?
A: No, this is a tool for being able to sell cheats without giving your .dll file to your users

### Q: Is this only for Counter Strike?
A: No! Although it is targeted towards CS:GO it can literally be used for any game that takes dll based cheats

### Q: Is this detected by VAC?
A: At the time of writing no. But make sure you change the signature of the loader to some extent.

### Q: If I am using this, do I have to give you credit?
A: The license for the project

### Q: Can I use this for a massive P2C?
A: Yes, but your stuff WILL get leaked eventually. I'd recommend using this for a private cheat for your friends with a max of like 30 members.

### Q: Do I need a website?
A: Yes and no. You can make it local only by using a tool such as XAMPP but if you want it to be available for others to use you should get a website. Port forwarding would work too but I advise against it.

### Q: How do I make paid usergroups on MyBB?
A: https://community.mybb.com/thread-123597.html ALSO if you wanna be a real meme and need invite codes: https://community.mybb.com/thread-113141.html


# Discord
You can contact me through this server by dming the bot (bot is not working you can still create issues in github and i will reply as soon as possible)

# Note
This loader is not safe to use for any P2C your stuff will get leaked eventually.
This loader is in beta state report all bugs to me.