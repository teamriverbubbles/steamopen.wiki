more info about the code can be found on https://developer.valvesoftware.com/wiki/Steam_browser_protocol

the functions are used to make the steam client do things e.g. open a game, buy a game

1. opensteamgame($appid, $args) is used to open steam games. put the game id into the first argument and the command line parameters

2. opensteamnong() opens add non steam game

3. opensteam2server($serverip, $port) allows the use of custom matchmaking like faceit for 

4. opensteamad($appid) Opens the store to an application's page.

5. opensteamnews($appid) Opens up the news page for an app.

6. opensteambackup($appid) Opens up the Backup Wizard.

7. opensteammedia() does something.

8. opensteamreqs($appid) does not work.

9. opensteamdefrag($appid) Defragments files of the application.

10. exitsteam() exits steam.

11. opensteamfri() opens the friends list.

12. opensteamadd($id) adds player to friends list.

13. opensteamfrifri($id) Shows list of users with whom you recently played.

14. opensteamjchat($id) joins a chat group.

15. opensteammessage($id) Send a message.

16. opensteamplayers() Showss recent players you've played with.

17. opensteamso() Toggle offline friends from friends list.

18. opensteamss() Toggle avatars in friends list.

19. opensteamsbn() Sorts friends list by name.

20. opensteamsa() set you as away

21. opensteamsb() sets you as busy

22. opensteamsi() set you as invisible

23. opensteamst() set you status for looking for trade.

24. opensteamsp() set your status to playing a game

25. opensteamsof() set your status to offline

26. opensteamson() sets your status to online.

27. opensteamfc() resets your configs.

28. opensteamgp() open guestpasses.

29. opensteamhp($id) open hardware promo

30.  opensteamin($id) install game on users computer

31.  opensteamina($id) install a addon on to the users computer.

32. opensteammp($command) does something with the music player
commands:
    play
    pause
    toggleplaypause
    playprevious
    playnext
    togglemute
    increasevolume
    decreasevolume
    toggleplayingrepeatstatus
    toggleplayingshuffled

33. opensteamnav($command) open steam page in the background.
commands:
downloads
games
games/details
games/details/<id>
games/grid
games/list
library/collection/hidden
media
music
tools

34. opensteamop($command) open site page in the foreground.
commands:
activateproduct
bigpicture
console
downloads
friends
games
games/details
games/grid
games/list
largegameslist
minigameslist
main
music
musicplayer
mymedia
news
registerproduct
tools
screenshots
servers
settings

35. opensteamourl($urli) opens a url in the steam browser 

36. opensteamoeurl($urli) opens url outside of something.

37. opensteampaypal() stops paypal.

38. opensteamprl($id) preload something.

39. opensteampub($name) opens a list of games published by that publisher.

40. opensteampur($id) buy something.

41. opensteampurs($id) buy a subscription.

42. opensteamruns($id) run game in safe mode

43. opensteamrunid($id) same as 1

44. opensteamsett($command) opens steam settings
commands:
account
friends
interface
ingame
downloads
voice

45. opensteamsstr() stops streaming.

46. opensteamstore($id) opens to a games store page.

47. opensteamsupport($params) open steam support.

48. opensteamsurvey($id) takes a survey.

49. opensteamuin($id) uninstalls a game.

50. opensteamuf() updates controllers Firmware

51. opensteamun($id) updates news.

52. opensteamval($id) validates game files 