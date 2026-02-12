INSTRUCTION:

http://natas25.natas.labs.overthewire.org
username: natas25   password: GHF6X7YwACaYYssHVY05cFq83hRktl4c
A page that shows a quote and lets you pick a language (?lang=en). "View sourcecode" available. Goal: natas26 password.

SOLUTION:

source: it includes a language file based on ?lang :
  function safeinclude($filename){
     // blocks "../" and anything containing "/etc/"
     if(strstr($filename,"../")) { logRequest(...); return false; }
     if(preg_match("/(\/etc\/|\/usr\/)/", $filename)) { ... return false; }
     ... include($filename);
  }
so this is LFI again (like natas7) but with two defences: it strips/blocks "../" and blocks paths containing /etc/. AND it WRITES a log file, logging my User-Agent, to:
  /var/www/natas/natas25/logs/natas25_<PHPSESSID>.log

two problems to beat:
1. bypass the "../" filter. the filter only removes the literal "../" once. classic trick: write "....//" -> after it deletes the inner "../" what's left is "../". so i can still traverse. (i can't reach /etc, but i don't need to.)
2. i can't read the password file directly (/etc blocked), so instead i POISON the log: i can control what gets written to the log via my User-Agent header. i put PHP code in my User-Agent, THEN include the log file itself -> php runs my code from inside the log. this is log poisoning -> LFI to RCE.

steps:
a) send a request with a malicious User-Agent (use Burp/curl -A):
   User-Agent: <?php echo file_get_contents("/etc/natas_webpass/natas26"); ?>
   (note my own PHP reads /etc, the FILTER only blocks /etc in the lang PATH, not inside code i execute.)
b) in the SAME session (same PHPSESSID cookie), include the log file using the "....//" bypass to walk to it:
   ?lang=....//....//....//....//var/www/natas/natas25/logs/natas25_<my PHPSESSID>.log

the included log gets executed, my injected php runs and prints:
oGgWAJ7zcGT28vYazGo4rkhOPDhBu34T

password for natas26:
oGgWAJ7zcGT28vYazGo4rkhOPDhBu34T

KNOWLEDGE:

two ideas combine here. (1) filter bypass: naive "remove the bad substring once" filters are defeated by overlapping patterns, "....//" survives one removal of "../" and becomes "../". always reject, don't sanitise-once. (2) log poisoning: if you control any text that lands in a file (User-Agent in an access log, an error message, etc) and you also have a Local File Inclusion, you put PHP in that text and then include the log, turning file-READ into code-EXECUTION. the defence is the same as natas7: whitelist includes, store logs where they can't be executed, and never include attacker-influenced paths.
