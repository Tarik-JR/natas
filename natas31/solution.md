INSTRUCTION:

http://natas31.natas.labs.overthewire.org
username: natas31   password: hay7aecuungiuKaezuathuk9biin0pu1
A "convert CSV to a table" file-upload form, backend is PERL. "View sourcecode" available. Goal: natas32 password.

SOLUTION:

source: it reads the uploaded file with the perl DIAMOND operator inside a loop, roughly:
  my $file = $cgi->param('file');
  ... while (<$file>) { print; }     # reading via <>
the deadly combo here is perl's <> (ARGV) magic together with a 2-argument-style open on a CGI param. there's a famous trick (see "The Perl Jam 2" talk): if you make the file parameter the literal string "ARGV", then <$file> becomes <ARGV>, the diamond operator, which OPENS AND READS whatever filenames are sitting in @ARGV. and in this CGI, @ARGV gets populated from the QUERY STRING. so i can make perl open and dump an arbitrary file by naming it in the query string, and perl's open will even treat a trailing "|" specially.

so i send the file parameter as "ARGV" and put the target in the query string with a pipe so perl opens it:
  /index.pl?/bin/cat%20/etc/natas_webpass/natas32%20|
with a multipart upload where the "file" field value is the string ARGV (use Burp to set the upload's file param to the text ARGV, or craft the multipart by hand).

perl runs /bin/cat /etc/natas_webpass/natas32 and prints:
no1vohsheCaiv3ieH4em1ahchisainge

password for natas32:
no1vohsheCaiv3ieH4em1ahchisainge

KNOWLEDGE:

perl's diamond <> reading from ARGV is "magic open": each element of @ARGV is opened with 2-arg open semantics, so an element ending in "|" runs as a command and the string "-" means STDIN. when a web app lets you influence the file handle/argument used by <> (here by setting the param to "ARGV" and feeding @ARGV from the query string), you get arbitrary file read and even command execution. the fix is the same as natas29: always use 3-argument open with an explicit mode, and never let user input choose the filehandle source.
