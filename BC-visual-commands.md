Several commands are related to animations in the game or game background:

* **/anim2** (animhere) to get a change on your facial expression

  Available anims are:
  - angry1, angry2, blink, blush1, blush2, blush3, blush4, blush5, chuckle, closeeyes, closemouth, confused
  - cuddle, cry, disoriented, distressed, droolreset, droolsides, frown, gaginflate, giggle, glare, grin
  - happy, iced, kiss1, kiss2, kiss3, laugh, lick, lipbite, narroweyes, neutral, openeyes, openmouth, pout
  - raisebrows, resetbrows, sad, smile, smirk, spanked, wink, worried

  Note: These anims are based and/or inspired by the FBC addon https://sidiousious.gitlab.io/bce/ - the name anim2 has been choosen to avoid conflict with this addon. The QAM anims are launched by a command, they are not triggered by a specific action or word.

* **/bg1** to extend the list of backgrounds that can be used to create or change a chat room in the main part of the game. It includes the asylum backgrounds and many hidden backgrounds such as the Pandora backgrounds. However, the Platform backgrounds can't be used with this command.

  You need to be administrator of the chat room to use this command, which does not modify the limited list of backgrounds available in your private room (to play with NPC) or in the asylum. 

  Important: do not use a tag to search for a specific background, because you will lose the asylum backgrounds this way (except if you use also BCX). You can use the search based on a name or just browse through the backgrounds until you find the one that interests you.

  **Note for BCX users** (https://github.com/Jomshir98/bondage-club-extended)

  BCX automatically adds most of the hidden backgrounds and puts them after the standard backgrounds with the [Hidden] tag. However, it ignores a few hidden backgrounds, such as the hypnotic backgrounds and does not remove duplicated backgrounds.

  It is recommended to enable BCX before loging and using the /bg1 command. By doing that, you will always have the maximum of non-platform backgrounds. QAM will remove all duplicated backgrounds and add all missing backgrounds.

* **/bg2** (number) to use the hidden Platform backgrounds. Number must be between 1 and 86. Use /bg2 or /bg2 0 to get the list of these backgrounds._

  You need to be administrator of the chat room to use this command.
.
* **/colorchanger** (option) to generate an animation with color changing on a part of any character. Only one target can be active at a time. 

  You will have 5 seconds to click on target and select area. If you are successful, the animation will start, otherwise you need to retry.

  Available options are: 
  - custom or set or select for the areas of your choice (maximum 10)
  - eyes
  - hair
  - reset or stop to stop the animation - note: the color does not back to its default value.

* **/pose2** (posehere) (target) to change the pose of any player

  This command is also used for a series of poses with the exercise option. Some poses can be used only on yourself.

  Availables poses are:
  - armsfree, belly, boxtied, cuffed, elbowtied, exercise, kneel1, kneel2, legsclosed, legsopen
  - pet, spreadarms1, spreadarms2, spreadeagle1, spreadeagle2, spreadlegs, stand, suspension, tapedhands
  - Only on yourself: jump, roof
  - Use /pose2 reset (target) to go back to neutral pose - if it fails on yourself when FBC ie enabled, use /pose baseupper

   Note: Many poses are based and/or inspired by the FBC addon https://sidiousious.gitlab.io/bce/ - the name pose2 has been choosen to avoid conflict with this addon. 

_IN NEXT VERSION, the list of available poses will be limited (as many poses are available in the improved pose menu)._

* **/see** (visionmode) (blurlevel) to force a specified vision mode and optionally a blur effect level, no matter you have items that make you blind or not, or your settings for the blur effect.

  Visionmode is a number between 0 and 3:
  - 0 normal vision - 1 light blindness - 2 normal blindness - 3 heavy blindness 

  Blurlevel is a number between 0 and 4:
  - 0 no blur effect - 1 light blur effect - 2 normal blur effect - 3 heavy blur effect - 4 total blur effect

* **/speak** or **/mouth** or **/speech** to enable mouth animation when talking in chat

* **/trsee** (visor) (deafening module) (chin strap) to change the settings of a worn Techno Helmet, even when you are bound

  Available visors:

  0 No visor - 1 transparent - 2 light tinted - 3 heavy tinted - 4 opaque - 5 hypnotic
 
  Available deafening modules:

  0 no module - 1 light - 2 heavy - 3 noise-cancelling
 
  Available options for chin strap:

  0 No chin strap - 1 chin strap

* **/vrsee** (background) (mode) (game) to change the settings of a worn VR Headset, even when you are bound

  Available backgrounds:

  0 No background - 1 Virtual World - 2 Dungeon - 3 High-Tech - 4 Ancient Ruins - 5 Trance
 
  Available modes:

  0 Passthrough - 1 VR off - 2 VR on - 3 VR on + Hide restraints
 
  Available games:

  0 No game - 1 Kinky Dungeon
