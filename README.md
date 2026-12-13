# discord-token-detections
Quick discord token theft monitor. Targeting rust-based Windows infostealer that someone sent me. Created in pseudocode and translated to YARA-L for the fun of it.

There is no promise that this works on your machine. As a matter of fact, this probably won't work for you at all. If you have Google SecOps on your personal machine, that's a different issue. Use Zeek or just don't open sketchy files if you don't want your discord account sending Mr. Beast scams.

Some caveats:
This only catches access to the token stored in localstorage. This won't catch the token being pulled from memory as that's a whole different ballgame. The Rust infostealer just goes for the low hanging fruit, which included the token stored in files.
SACL needs to be active. Sysmon isn't reading file reads by default so you need to turn on Audit File System and set a ReadData audit SACL on %APPDATA%\discord\Local Storage. That'll capture the 4663 event.
The allowlists are kinda cooked. Tracks most SIEM and EDR solutions but why would Discord be running there? Set known readers yourself.
Windows only. I don't have a mac to test this on nor do I feel the hand-holding of iOS would let you.
