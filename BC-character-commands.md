## Inventory commands

Two commands are related to your inventory:

* **/giveeverything** to get all clothes and items, including those you can normally have only after a specific action in the game, or that are hidden

  Note: a few interesting items can't normally be used even on yourself: suitcase, wooden maid tray, wooden paddle for example. However, you can use them on yourself with the /unrestrict command - see [BC misc commands](https://github.com/tetris245/tetris245/wiki/BC-misc-commands).

* **/resetinventory** to remove from your inventory all the clothes and items that are not provided when playing the first time.

   A warning is included, you need to confirm with /resetinventory yes

## Name commands 
**Will work only in future version 1.4 with R80 and higher**

* **/name** (newnamehere) to temporarily change the nickname of your character in most chat messages corresponding to your actions. 

  Normal characters (also from non-English alphabets), numbers and spaces are accepted by this command.

  The new nickname will be preserved after a manual or automatic relog, but not after a page refresh or a complete log out/in (as when you leave the club and log in again), which will reinstall the normal nickname.

  Note: To preserve a temporary nickname, don't use the title menu if you want to change your title, but use the /title command (see below).

* **/savename** to give a definitive status to a temporary nickname

  After using of this command, your new nickname will not be lost after a page refresh or a complete log out/in.

## Roles commands

Four commands are related to the roles you want to play or quit in the Bondage Club, the changes can be checked in your profile:

* **/becomeownlover** to become your own lover. A warning for a possible glitch is included, you need to confirm with /becomeownlover yes.

  After 7 days, you can use this command again to make evolve the relationship (dated to engaged, engaged to married).

  The relationship can only be broken by going to the Management.

* **/becomeownowner** to become your own owner. 

  After 7 days, it is not possible to leave the trial period, due to game restrictions linked to extreme mode preventing an owner to break the relationship with a sub.

  The relationship can only be broken by going to the Management.

* **/roleplay** (rolehere) to start a role

  Available roles are: 
  - clubmistress, clubslave, doctor, headmaid, kidnapper, maid, masterkidnapper, mistress, nurse
  - oraclea, oraclec, oraclem, oraclev, patient, permanentpatient, sagea, sagec, sagem, sagev

  The last character for the oracle and sage roles corresponds to a specific magic school house: 
  
  a = House Amplector, c = House Corporis, m = House Maiestas, v = House Vincula

  Be careful with the clubslave role, you will be forced to complete the club slave contract.

  Note: Future version 1.4 will use the correct names for the 8 magic roles, so the list will become:
  - clubmistress, clubslave, doctor, headmaid, kidnapper, maid, magician, magus, masterkidnapper
  - mistress, nurse, oracle, patient, permanentpatient, sage, sorcerer, warlock, witch, wizard

* **/rolequit** (role or clubarea here) to cease playing a role

  Available options are:
  - asylum to cease being doctor, nurse, patient or permanent patient
  - clubslave to break the club slave contract
  - kidnapper to cease being kidnapper or master kidnapper
  - magician to cease one of the 8 magic roles
  - management or mistress to cease being mistress or club mistress
  - sorority or maid to cease being maid or headmaid

## Stats commands

Three commands allow to increase your stats in the game, the changes can be checked in your profile:

* **/maxstatistics** to get max statistics, especially for your skills, reputation and money.

  However, some things need to be changed manually - see the roles commands

* **/money** (valuehere) to change the value corresponding to the money you own. 

  Value can be positive or negative, but in the last case, you will not be able to buy new clothes or items, you will need to work to pay your debts and get enough money to get new things in the shop.

* (in future version 1.4) **/skill** (skill) (level) to change the level of a specified skill

  Available skills: bondage, dressage, evasion, infiltration, lockpicking, selfbondage, willpower.

  Level must be between 0 and 10.

## Title command 
**Will work only in future version 1.4 with R80 and higher**

* **/title** (newtitlehere) to choose a new title without using the title menu, when you want to preserve a temporary nickname. The change can be checked in your profile.

  You will find below the titles that will be accepted, it's the official name in BC code, not the displayed title in many cases.

  By default, the 10 following titles can be used: Angel, Bunny, Demon, Doll, Foxy, Kitten, Patron, Puppy, Succubus, Switch.

  If you have used the /maxstatistics command, these titles become accessible: 
  - Baby, BondageBaby, CollegeStudent, DL (for Diaper Lover), Duchess, Houdini, LadyLuck, LittleOne, Nawashi
  - InfilrationSuperspy (because your Infiltration skill has been increased to 10) - note: one 't' is missing in BC code
  - PonyAlicorn (because your Dressage skill has been increased to 10)
  - PonyFoal (because you have both Dressage skill and ABDL reputation at least equal to 1)
  
  If you have used the /roleplay command, you will have access to other titles (not all at the same time, as it is linked to the choosen role and can also be influenced by /maxstatistics)
 
  If you have used the /skill command, the available Dressage and Infiltration titles will be different according your skill level.

  The GGTS titles depend on your GGTS level.

  Note: WIP - Many titles are really too long in BC code, it will be simplified for this commmand.

  

