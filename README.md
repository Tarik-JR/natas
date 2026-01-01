Natas is the OverTheWire wargame that teaches the basics of server-side web security. Where Bandit was all about the Linux shell and SSH, Natas is all about the browser, HTTP, and the things that go wrong on the server side of a website.

There is NO SSH here. Every level is just a website:
http://natasX.natas.labs.overthewire.org   (X is the level number, 0 to 34)

Each level has the password for the NEXT level hidden somewhere on (or behind) its own website. Your job is to find/extract it, then use it to log into the next level.

HOW YOU LOG IN:
The site uses HTTP Basic Auth. A login box pops up.
  username: natasX
  password: the password you found on level X-1
So natas0's password is "natas0", and after that every password is the 32-char string you pulled out of the previous level.

HOW THESE NOTES ARE ORGANISED (same as my Bandit notes):
  natasXX/solution.md  -> my walkthrough: INSTRUCTION, SOLUTION, KNOWLEDGE
  natasXX/key.txt      -> the password I FOUND on level XX (= the login password for level XX+1)
So if I'm stuck logging into natas08, the password is in natas07/key.txt.

The early levels (0-6) are pure recon: read the source, the robots.txt, the obvious files. The middle (7-17) is the classic web bug tour: LFI, command injection, file upload, XOR, SQLi (blind/boolean/time). The late levels (18-27) are sessions, cookies, PHP type juggling and weird MySQL behaviour. The last stretch (28-33) gets niche: ECB block shuffling, Perl/CGI tricks, and PHP phar deserialisation.

You can play it at https://overthewire.org/wargames/natas/
