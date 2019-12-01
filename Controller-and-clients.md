## What it is
This repository contains a utility for interacting with bot scripts via stdin and stdout. 
## Requirements
POSIX system (though this may change), Python 3.3+ and [`pexpect`](https://pexpect.readthedocs.io) (available from PyPI).
## Concept
1. The controller script starts.
2. For each of the bot scripts:
   1. The controller launches them in a terminal.
   2. The controller sends `###GAME START###\n` to their stdin.
   3. The controller waits for `###GAME START ACK###` from their stdout, or errors if it is not received in time.
3. Every turn:
   1. For each bot script:
      1. The controller sends `===INPUT START===\n` to their stdin.
      2. The controller optionally sends input to their stdin.
      3. The controller sends `===INPUT END===\n` to their stdin.
      4. The controller waits for `===OUTPUT START===` from their stdout, or returns None if it is not received in time.
      5. The controller waits for `===OUTPUT END===` from their stdout, or returns None if it is not received in time.
      6. The controller returns anything sent to stdout between 3.i.d and 3.i.e.
4. For each bot script:
   1. The controller sends `###GAME END###\n` to their stdin.
   2. The controller waits for `###GAME END ACK###` from their stdin, or skips to 4.iii if it is not received in time.
   3. The controller kills the bot script.
## Planned features
* Handling of stderr.
* ~~Some reasonable timeout for the bots to respond to `INPUT END`, `GAME START` and `GAME END` to prevent the controller hanging on them forever (currently the controller errors after 30s).~~ (complete)
* Handling of the bot script exiting.
* More client (bot) wrappers, currently only a Python 3 wrapper exists.