INSTRUCTION:

http://natas8.natas.labs.overthewire.org
username: natas8   password: DBfUBfqQG69KvJvJ1iAbMoIpwSNQ9bWe
Same kind of "enter the secret" form as natas6, with a "View sourcecode" link. Goal: natas9 password.

SOLUTION:

i open the source. this time the secret isnt sitting in a file, its hardcoded but ENCODED, and they show me the encoding functions:

  function encodeSecret($secret) {
      return bin2hex(strrev(base64_encode($secret)));
  }
  $encodedSecret = "3d3d516343746d4d6d6c315669563362";
  if(encodeSecret($_POST['secret']) == $encodedSecret) { ...print natas9 password... }

so encoding is: base64_encode -> reverse the string -> hex encode. all three steps are perfectly reversible. i just run them backwards on $encodedSecret:
1. hex decode (hex2bin)  -> turns 3d3d... back into bytes
2. reverse the string (strrev)
3. base64 decode

i can do it in a php one-liner, or honestly in the shell:
echo "3d3d516343746d4d6d6c315669563362" | xxd -r -p | rev | base64 -d ; echo
that spits out:
oubWYf2kBq

now i type oubWYf2kBq into the form and submit. server says:
The password for natas9 is W0mMhUcRRnG8dcghE4qvk3JA9lGt8nDl

password for natas9:
W0mMhUcRRnG8dcghE4qvk3JA9lGt8nDl

KNOWLEDGE:

base64 and hex are ENCODINGS, not encryption. they scramble nothing secret, theyre just reversible representations of bytes, so anyone can undo them. when a "secret check" is built only out of reversible encodings (base64/hex/reverse), you recover the input by applying the inverse steps in reverse order. real secrecy needs a one-way function (a hash like SHA-256) or actual encryption with a key you DON'T hand to the attacker.
