Several commands are related to animations in the game or game background:

* **/anim2** (animhere) to get a change on your facial expression

  Available anims are:
  - angry1, angry2, blink, blush1, blush2, blush3, blush4, blush5, chuckle, closeeyes, closemouth, confused
  - cuddle, cry, disoriented, distressed, droolreset, droolsides, frown, gaginflate, giggle, glare, grin
  - happy, iced, kiss1, kiss2, kiss3, laugh, lick, lipbite, narroweyes, neutral, openeyes, openmouth, pout
  - raisebrows, resetbrows, sad, smile, smirk, spanked, wink, worried

  Note: These anims are based and/or inspired by the BCE addon https://sidiousious.gitlab.io/bce/ - the name anim2 has been choosen to avoid conflict with this addon. The QAM anims are launched by a command, they are not triggered by a specific action or word.

* **/bg1** to extend the list of backgrounds that can be used to create or change a chat room in the main part of the game. It includes the asylum backgrounds and many hidden backgrounds such as the Pandora backgrounds. However, the Platform backgrounds can't be used with this command.

  You need to be administrator of the chat room to use this command, which does not modify the limited list of backgrounds available in your private room (to play with NPC) or in the asylum. 

  **Note for BCX users** (https://github.com/Jomshir98/bondage-club-extended)

  BCX automatically adds most of the hidden backgrounds and puts them after the standard backgrounds with the [Hidden] tag. However, it ignores the asylum backgrounds and a few hidden backgrounds, such as the hypnotic backgrounds. 

   When using version 1.3 of QAM, you must always enable BCX before loging, otherwise you will get a crash. The positive side of this situation is that you will always have the maximum of non-platform backgrounds when using the /bg1 command, without risk to see removal of asylum backgrounds by BCX (what happened in previous versions when BCX was enabled after the command).

   The crash issue will be fixed in version 1.4. For the reasons explained above, it will still be recommended to enable BCX before loging and using the /bg1 command.

* **/bg2** (number) to use the hidden Platform backgrounds. Number must be between 1 and 45. Use /bg2 0 to get the list of these backgrounds.

  You need to be administrator of the chat room to use this command.
  
* **/colorchanger** (option) to generate an animation with color changing on a part of any character. Only one target can be active at a time. 

  You will have 5 seconds to click on target and select area. If you are successful, the animation will start, otherwise you need to retry.

  Available options are: 
  - custom or set or select for the areas of your choice (maximum 10)
  - eyes
  - hair
  - reset or stop to stop the animation - note: the color does not back to its default value.

* **/pose2** (posehere) (targetname) to change the pose of any player

  This command is also used for a series of poses with the exercise option. Some poses can be used only on yourself.

  Availables poses are:
  - armsfree, boxtied, cuffed, elbowtied, exercise, kneel1, kneel2, legsclosed, legsfree (*), legsopen, onhorse (*) 
  - pet, sleep (**), spreadarms1, spreadarms2, spreadeagle1, spreadeagle2, spreadlegs, stand, suspension, tapedhands
  - Only on yourself: jump, roof
  - Use /pose2 reset (targetname) to go back to neutral pose

  (*) removed in future version 1.4 - (**) belly in 1.4

   Note: Many poses are based and/or inspired by the BCE addon https://sidiousious.gitlab.io/bce/ - the name pose2 has been choosen to avoid conflict with this addon. 

* **/speak** or **/mouth** or **/speech** to enable mouth animation when talking in chat

  

