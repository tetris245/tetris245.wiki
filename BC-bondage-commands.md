Several commands are related to bondage:

## Simple commands

* **/pet** to become a fully restrained pet girl. The type of pet and bondage is random.

+ **/randomize** (targetname) to put the specified player in random bondage, after having randomly changed underwear and clothes. 

  It is actually the combination of several commands: /restrain (see below), /naked, /underwear and /clothes (see [BC clothing commands](https://github.com/tetris245/tetris245/wiki/BC-clothing-commands)).

* **/restrain** (targetname) to put the specified player in random bondage without changing the clothes

* **/solidity** (value) to change the solidity of your most current bindings. The value must be between 1 and 99. 

  When low values will make your escape more easy, high values will make it impossible!

  Note: this command does not change the solidity of some modular items whose the difficulty is actually the sum of hardcoded values for each module.


## Lock command

(only in future version 1.3)

This command allows to add locks on all lockable items for the specified player. The lock type is specified by a number between 1 and 16.

It will not change the lock on already locked items. It will not work on another player for lover locks if you are not lover or owner of the specified player. It will not work on another player for owner locks if you are not owner of the specified player.

The syntax is different according the used lock.

* **/lock** (targetname) (locktype) for these 8 locks:

  1 Metal - 2 Exclusive - 3 Intricate - 4 High Security - 5 Pandora - 6 Mistress - 7 Lover - 8 Owner 

* **/lock** (targetname) (locktype) (r) for this lock: 9 Five Minutes

  The **r** parameter can be used to allow automatic removal of the item when the lock timer runs out. 

* **/lock** (targetname) (locktype) (code) for this lock: 10 Combination

  The code must be between 0 and 9999.


(...)