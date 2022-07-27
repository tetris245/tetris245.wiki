Several commands are related to talking. Note that the different garbling commands have as effect that your messages are garbled before being sent to the server, they can't therefore be ungarbled by a cheat command or tool.

## Temporary commands

* **/action** (stuffhere) or **/a** (stuffhere) to insert an action

* **/babytalk** (stuffhere) or **/b** (stuffhere) to speak once as a baby

* **/gagheavy** (stuffhere) or **/gv** (stuffhere) to speak once in heavy gag talk

  Note: /gv has been choosen in stead of /gh to avoid conflict with the ghostadd/remove standard commands.

* **/gaglight** (stuffhere) or **/gl** (stuffhere) to speak once in light gag talk

   IN NEXT VERSION: The current /gaglight and /gagheavy commands will be merged in a new version of the /gagtalk command.

   Syntax will be /gagtalk (talkmode) (stuffhere) - Talkmode is a number between 1 and 8:
   - 1 very light gag talk - 2 light gag talk - 3 easy gag talk - 4 normal gag talk 
   - 5 medium gag talk - 6 heavy gag talk - 7 very heavy gag talk - 8 total gag talk

* IN NEXT VERSION: **/s1** (stuffhere) to speak once in light stuttering mode

* IN NEXT VERSION: **/s2** (stuffhere) to speak once in normal stuttering mode

* IN NEXT VERSION: **/s3** (stuffhere) to speak once in heavy stuttering mode

* IN NEXT VERSION: **/s4** (stuffhere) to speak once in total stuttering mode


## Permanent commands

* **/gagtalk** to enable/disable decoding of gagged people talking 

  It will become /gagcode IN NEXT VERSION + improved by using lillyBC gagspeak function (https://github.com/lillyBC/bcTampermonkeys):
  - works also against deafness
  - in decoder mode, displays both versions of the message

* IN NEXT VERSION: **/hear** (hearmode) to force a specified hearing mode, no matter you have items that make you deaf or not.

  Hearmode is a number between 0 and 4:

  - 0 normal hearing - 1 light deafness - 2 normal deafness - 3 heavy deafness - 4 total deafness

* **/moaner** to apply specific moans when you're horny and stimulated. More info in [BC fun commands](https://github.com/tetris245/tetris245/wiki/BC-fun-commands).

* IN NEXT VERSION: **/stutter** (stuttermode) to force a specified stuttering mode, no matter you are vibed or not.

  Stuttermode is a number between 0 and 4:

  - 0 no stuttering - 1 light stuttering - 2 normal stuttering - 3 heavy stuttering - 4 total stuttering

* **/talkbaby** to enable/disable talking like a baby

  Do not enable this mode when the talkgag light or heavy mode is activated, first disable the talkgag light/heavy mode.

* **/talkgag** (mode) to enable/disable a gagtalk mode. It can be light or heavy.

  Remember to only use one at a time! Besides, these modes are incompatible with the /talkbaby mode. 

  Always disable the current mode before enabling another mode!

* IN NEXT VERSION: **/talk** (talkmode) which merges talkbaby and talkgag and gives more options of gag talk sent to the server.

  Talkmode is a number between -1 and 8:

  - -1 baby talk - 0 normal talk - 1 very light gag talk - 2 light gag talk - 3 easy gag talk
  - 4 normal gag talk - 5 medium gag talk - 6 heavy gag talk - 7 very heavy gag talk - 8 total gag talk

* **/whisper** (target) to set whisper target
