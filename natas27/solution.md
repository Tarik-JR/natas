INSTRUCTION:

http://natas27.natas.labs.overthewire.org
username: natas27   password: 55TBjpPZUUJgVP5b3BnbG6ON9uDPVzCJ
A login form (username + password). "View sourcecode" available. Goal: natas28 password.

SOLUTION:

source: it's a login backed by a MySQL users table. the logic:
- if the username/password row exists -> log in and PRINT that user's stored data (including their password).
- if the username does NOT exist yet -> it CREATES the user with whatever password i gave.
the queries are properly escaped (mysql_real_escape_string), so no classic SQLi. instead the bug is in MySQL itself, two quirks combined:
1. the username column is VARCHAR(64): inserting a longer string is silently TRUNCATED to 64 chars.
2. MySQL's = comparison IGNORES trailing spaces ("natas28" = "natas28   " is true).

i can't register "natas28" (it already exists). but i can register a padded version that truncates back down to "natas28" + trailing spaces, which MySQL treats as a NEW distinct string on insert but as EQUAL to "natas28" on lookup. then logging in surfaces the real natas28 row's data.

steps:
1. register a user. username = "natas28" then a pile of spaces so the whole thing is >64 chars, then a stray char, e.g.:
   username = "natas28" + (53 spaces) + "x"     (total > 64)
   password = abc123
   on INSERT this truncates to 64 chars = "natas28" + spaces (the trailing "x" falls off the end).
2. now log in with:
   username = natas28      password = abc123
   the SELECT matches my padded row (trailing spaces ignored), the login succeeds, and the page prints the stored password for natas28:
JWwR438wkgTsNKBbcJoowyysdM82YjeF

password for natas28:
JWwR438wkgTsNKBbcJoowyysdM82YjeF

KNOWLEDGE:

this is SQL truncation + trailing-space equality, a logic bug in the DATABASE rather than an injection. VARCHAR(n) silently chops oversized input, and CHAR/VARCHAR "=" comparisons treat trailing spaces as insignificant. together they let you "register" a string that collides with an existing reserved username (the classic "admin            x" attack to hijack the admin account). defences: enforce length limits in the app BEFORE insert, set strict SQL mode (so truncation errors instead of silently chopping), and add a UNIQUE constraint plus your own normalised equality. escaping (which they did) doesn't help here, because nothing was injected.
