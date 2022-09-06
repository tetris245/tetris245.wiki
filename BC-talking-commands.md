Several commands are related to talking or whispering.

Note that the different garbling commands have as effect that your messages are garbled before being sent to the server, they can't therefore be ungarbled by a cheat command or tool.

## Temporary commands

* **/babytalk** (stuffhere) or **/b** (stuffhere) to speak or whisper once as a baby 

* **/gagtalk** (talkmode) (stuffhere) to speak or whisper once in gag talk 

   Talkmode is a number between 1 and 9:
   - 1 very light gag talk - 2 light gag talk - 3 easy gag talk - 4 normal gag talk 
   - 5 medium gag talk - 6 heavy gag talk - 7 very heavy gag talk - 8 total gag talk
   - 9 real gag talk (the gaglevel is based on worn items)

* **/s1** (stuffhere) to speak or whisper once in light stuttering mode

* **/s2** (stuffhere) to speak or whisper once in normal stuttering mode

* **/s3** (stuffhere) to speak or whisper once in heavy stuttering mode

* **/s4** (stuffhere) to speak or whisper once in total stuttering mode


## Permanent commands

* **/gagcode** to enable/disable decoding of gagged people talking 

  Since version 1.5.0, this command is improved by using lillyBC gagspeak function (https://github.com/lillyBC/bcTampermonkeys):
  - works also against deafness
  - in decoder mode, displays both versions of the message (only when the original message sent to the server was ungarbled)
  - can't display both versions of whispers as they are not decoded

* **/hear** (hearmode) to force a specified hearing mode, no matter you have items that make you deaf or not.

  Hearmode is a number between 0 and 4:

  - 0 normal hearing - 1 light deafness - 2 normal deafness - 3 heavy deafness - 4 total deafness

* **/moaner** to apply specific moans when you're horny and stimulated. More info in [BC fun commands](https://github.com/tetris245/tetris245/wiki/BC-fun-commands).

* **/stutter** (stuttermode) to force a specified stuttering mode to talk or whisper, no matter you are vibed or not.
 
  Stuttermode is a number between 0 and 4:

  - 0 no stuttering - 1 light stuttering - 2 normal stuttering - 3 heavy stuttering - 4 total stuttering

* **/talk** (talkmode) to enable/disable a specific talk or whisper mode, no matter you are gagged or not.

  Talkmode is a number between -1 and 9:

  - -1 baby talk - 0 normal talk - 1 very light gag talk - 2 light gag talk - 3 easy gag talk
  - 4 normal gag talk - 5 medium gag talk - 6 heavy gag talk - 7 very heavy gag talk - 8 total gag talk
  - 9 real gag talk (the gaglevel is based on worn items) 

   Notes:

  - The /talk 9 command needs to be used again when gagging items have been added or removed.

  - The effect will be doubled in real baby talk (but not in real baby whispers) when using /talk 9.

* **/whisper** (target) to set whisper target
