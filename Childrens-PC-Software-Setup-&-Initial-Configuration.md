
## Section One: Windows Setup on a NEW PC. If setting up on AWE PC skip to section Two.

1. Factory reset PC
2. Once restated & you see the initial setup screen, Press shift+F10 to bring up
command prompt
3.
4. Complete initial setup, connect to internet & perform windows updates using the
following credentials for the initial user account - DO NOT domain join this PC yet
Account Name: PSPL-Kids## where ## is an increasing sequentially number
identifying each unique device
Password: ********
5. When asked, select the “for Work or School” option
6. When asked for email, enter pspl.kids01@pspl.org for username
7. ***** for password
8. This should allow you to skip this step even though the account does not exist in
domain
9. Uncheck all the boxes pertaining to sharing of information with microsoft
10. When asked to register for an Acer account (on the Acer AIO pc’s) press next
button to skip
11. Uncheck all the boxes pertaining to sharing of information with Acer
12. Press blue Next button
13. OOBE setup will complete, proceed to next step once at windows desktop
## Section Two: Creating User account on existing AWE computer
14. Once at windows desktop, keyboard input: Win+R
15. Type cmd then keyboard input: press & hold ctrl+shift while hitting enter
16. Approve the UAC prompt
17. Type: net user /add pspl.kids### SawyierKids305 where ### is a unique
sequentially increasing device ID
18. Type: net localgroup administrators pspl.kids### /add - ### should match the ###
input in previous step
19. Type: shutdown -r -f -t 0 to reboot
20. Once back at login screen, login with the new pspl.kids001 account with the
SawyierKids305 password
21. Wait for setup to complete &uncheck all 6 boxes for sharing data with microsoft
22. Then proceed to next step once at desktop screen
23. Once logged in with the local account, keyboard input: Win+R
24 Type cmd
24. Type cmd
25. Press Ctrl+Shift+Enter
26. Choose yes at UAC prompt to bring up admin command terminal
27. Type: net user /remove pspl.kids01 to delete the associated microsoft version of
this account
28. Close the command prompt
29. Click start
30. Click on microsoft edge
31. Uncheck the boxes to make Microsoft experience something something
32. Press blue confirm button
33. Uncheck “join microsoft rewards program”
34. Press the grey “Skip” button
35. Keyboard input: Alt+Left arrow
36. Keyboard input: Ctrl+L
## Section Three: Installing Gcompris. For Magic Desktop Skip to Section Three
37. Type: gcompris.net then press enter
38. Click on “downlaod gcompris”
39. Scroll down to Gcompris XX for windows 64 bit, click on that link to download
40. instrOnce installed, press Ctrl+J to bring up downloads
41. Click on “Show in Folder” link under the first entry in list or click on folder icon to
bring up downloads folder
42. Left click once on the downloaded file
43. Keyboard input: Alt+enter
44. Check the box labeled “Unblock”
45. Press OK button
46. Double click on installer
47. Choose Yes at UAC prompt
48. Select add gcompris to all users
49. Check the create desktop shortcut box
50. Press next repeatedly until program finishes installing
51. Select the Yes option to download assets for your language, which is english
## Section Four: Installing Magic Desktop
1. At this point your cursor should be in the address bar of the browser
2. Type the following: https://magicdesktop.com/kiosk/
This installer may be migrated to a network share at some point instead
3. Press Enter
4. Click “Download”
5. Keyboard input: Ctrl+J
5. Keyboard input: Ctrl+J
6. Click “Show in Folder” in the downloads list next to the magic desktop installer
7. New explorer window will open with magic desktop highlighted
8. Keyboard input: Alt+Enter
9. Mark checkbox: “Unblock”
10. Press Enter
11. Right click on magic desktop installer
12. Run as administrator
13. Allow installation to finish completely
14. Magic desktop pre-config control panel opens. If not automatically launched,
navigate to desktop & double click “Magic Control” icon
15. Click on “Profile & Settings” if it does not automatically open
16. Create user account matching the username used for the Windows User account
17. Check the box to automatically end session after 45 minutes
18. Change the time for timeout set to 45 minutes
19. Create an administrative password to allow software overrides
20. You’ll be taken to the Online setup, uncheck the boxes for the following:
Any entry containing the word: Online
21. Once the administrative setup is complete you’ll go to the programs section to
allow additional programs to run in sandbox. The only program you should add to this
list would be Gcompris if installed
22. Enable relevant features
23. Exit Magic Control panel
24. Keyboard input: Win+R
25. Keyboard input: control
26. Keyboard Input: Enter button
27. At top right of window, left click on “