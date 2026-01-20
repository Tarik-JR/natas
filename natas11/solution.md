INSTRUCTION:

http://natas11.natas.labs.overthewire.org
username: natas11   password: U82q5TCMMQ9xuFoI3dYX61s7OZD9JKoK
The page lets you change the background color and says "Password: NO (because showpassword is no)". Theres a "View sourcecode" link. Goal: natas12 password.

SOLUTION:

source: my settings live in a cookie that is base64( xor_encrypt( json_encode($data), $key ) ). the default data is:
  array("showpassword"=>"no", "bgcolor"=>"#ffffff")
and if showpassword == "yes" it prints the natas12 password. so i need to forge a cookie where showpassword is "yes". problem: i dont know $key. but i DO know the plaintext (that default json) AND the ciphertext (my current cookie). XOR is reversible, so:
  key = ciphertext XOR plaintext

steps:
1. base64-decode my current cookie -> raw ciphertext bytes.
2. XOR those bytes against the known json string -> the key repeats; it turns out to be "qw8J".
3. now build the json i WANT: {"showpassword":"yes","bgcolor":"#ffffff"}, XOR it with key "qw8J", base64 encode -> my forged cookie.

i wrote a tiny php script (same xor_encrypt function from the source) to do steps 1-3. the forged cookie comes out as:
ClVLIh4ASCsCBE8lAxMacFMOXTlTWxooFhRXJh4FGnBTVF4sFxFeLFMK

i set that as the "data" cookie (dev tools or curl -b "data=...") and reload. now showpassword is yes and the page prints:
The password for natas12 is EDXp0pS26wLKHZy1rDBPUZk0RKfLGIR3

password for natas12:
EDXp0pS26wLKHZy1rDBPUZk0RKfLGIR3

KNOWLEDGE:

XOR is symmetric: A XOR B XOR B = A. so if you know any plaintext/ciphertext pair you can recover the key (key = plaintext XOR ciphertext), this is a "known-plaintext attack". using a short repeating-key XOR to protect client-side data is broken, especially when the server hands you a known default value (the json) every time. once the key is out, you can re-encrypt ANY data you like and the server trusts it. real fix: keep state server-side, or use authenticated encryption with a server-only key so forged values fail an integrity check.
