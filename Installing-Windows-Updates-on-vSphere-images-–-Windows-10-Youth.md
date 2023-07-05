Installing Windows Updates on VMWare vSphere images – Windows 10 Youth
Suggestion testing
1. Open new browser window
2. Navigate to http://10.0.0.49/
3. Login with server account credentials
4. Locate the sidebar on the left side of the window
5. Expand the entry: “vCenter.pspl.org”
6. Expand entry: “PSPL”
7. Expand entry: “PSPL_Main”
8. Scroll Down to entry: “Windows 10 Youth” & select it
9. In the right side of the window, near the top next to the title: Windows10Mast, select the link labeled: “Actions”
10. Select the entry “Power On”
11. Click on link: “Actions” again
12. Click on entry: “Open Remote Console”
13. This opens the instance in vmware remote console window. If VMWare remote console is not installed, this will
open in a browser tab or browser window instead.
14. If not logged in already, at the top of the vmware remote console, click on the text reading: “VMRC”
15. Click on the option to “Send Ctrl+Alt+Del” to bring up windows login prompt
16. Sign in with the following Credentials:
a. Account: pspl
b. Password: *****
17. Wait for login to complete, this will be indicated by the PCRes sign in screen instead of the windows desktop. If
the desktop loads first, wait a few minutes for the PCRes sign in screen to open instead, you will have to do
this regardless so continue to step #18 now
18. Keyboard input press & hold: Ctrl then mouse input: Left Click on PCRes icon at bottom left of window
19. New password input box will appear at bottom center of window
20. Keyboard input: ***** into the password field
21. Keyboard input: Enter button
22. Select the option to “Log in as super user” to proceed to the windows desktop
23. Keyboard Input: Windows Button
24. Click on the Gear icon on the left side of the start menu, if hovered over will display the word “Settings”
25. New window with title: “Settings” will open
26. Select the entry labeled “Update & Security” near the bottom of the list
27. On left side of the window, click on the entry headed: “Windows Update”
28. Click on the button on the right of the update window labeled: “Check for updates”
29. Once update checking is complete, click on button labeled: “Install Updates”
30. Wait for update installation to complete on all tasks in the list of available updates. This may take several
minutes or up to several hours depending on the amount & size of the updates. Once all the updates show the
status as: “Pending Restart” proceed to step #31.
31. Click on the blue link labeled: “View Optional Updates”
32. Install, where applicable, the needed optional updates. Speak with manager for guidance in this respect
33. Click on the button labeled: “Restart Now”
34. Wait for the vsphere instance to finish rebooting
35. Sign back in with the pspl account
36. Open settings again & check to see windows updates were all successful & no new updates are showing as
available for downloading or installing (refer to steps 23-29 to perform this procedure one more time if needed)
37. Keyboard input: Windows button+R
38. Type: “control”
39. Keyboard input: Ctrl+Shift+Enter to open an elevated control panel window
40 Cli k bl li k “U i t ll ” t th b tt f th l ft l
40. Click on blue link “Uninstall a program” at the bottom of the left column
41.
42. Scroll down in the list of programs to “VMware Tools” entry & left click it
43. Select the button above the list of programs labeled: “Uninstall” to uninstall VMware tools
44. Once uninstallation is complete, select NO to the restart prompt & proceed to next step
45. Scroll down in the list of available programs & select “Vmware Horizon Agent”
46. Click the button labeled: “Uninstall”
47. If prompted about programs being open & hindering vmware horizon agent from being uninstalled, click on
Retry the first time you see this dialog box appear then proceed to next step
48. If the dialog box appears again indicating applications are still running that are preventing vmware horizon
agent uninstallation, proceed to step #49. Otherwise, skip ahead to step #53
49. Keyboard input: Ctrl+Shift+Esc
50. Click on tab labeled “Processes”
51. Click on & end tasks for the following programs:
A, bioconnect.exe
B. onestop.exe
C. start
D. microsoft text input application
E. startup.bat
F. Task manager
52. If not all of the above listed programs are running, just terminate the ones that are listed that ARE, culminating
with the termination of the task manager process itself & proceed to step #53.
53. Once the prompt to restart the computer appears, select the option to proceed with the device restart
54. Once the device has restarted & finishes rebooting & is in the state of having both the vmware Agent &
Vmware tools NOT installed, proceed to step #55
55. Once back at the startup screen, navigate to the VMRC button at the top left of the vmware remote console
window & click on that button
56. Select the entry labeled “Send ctrl+alt+delete” to bring up the sign in prompt
57. Refer back to steps #16-22 to complete the sign in process & proceed to step #58 when you are back at the
windows desktop
58. Close the command prompt & any dialogs open by default after loading the desktop & proceed to step #59
59. Keyboard input: Windows+R
60. Type: explorer.exe C:\Disks
61. Keyboard input: Enter
62. Scroll down to the entry labeled “VMware-horizon-agent-x86………exe” & right click on it
63. Select the option labeled “Run as Administrator” to begin reinstalling the vmware horizon agent
64. Select the first radio button entry to accept the terms of the license agreement
65. Click on the button labeled: “Next”
66. Select the entry for IPv4 when presented with the option between IPv4 & IPv6
67. Click on the button labeled: “Next”
68. Leave all the default settings enabled on the custom setup page during the installation process & click next
69. Click on the button labeled: “Install”
70. Once the installer completes, restart the computer
71. Once vmware horizon agent is installed & the computer has restarted, refer back to steps #16-22 to sign back
in again
72. Refer back to steps #58-61 & then proceed to step #73 to sign in again after the post vmware-horizon-agent
installation reboot is complete
73. Once signed in with the pspl account & are past the PC Reservation login screen as superuser & you are back
at the windows desktop proceed to step #74
74. Minimize the vmware remote console window for the time being & go back to the vsphere page from which you
launched the remote console window from initially
75. Once back in the vsphere client page (http://10.1.0.49/) for Windows10Mast vmware image, locate the button
l b l d “A ti ” & li k it
labeled “Actions” & click on it
76. Move the mouse to the entry in the Actions menu labeled “Guest OS” & hover over it to expand the submenu
77. Click on the entry labeled “Install VMWare Tools”
78. Allow the installer to finish mounting the vmware tools installer into the guest image & go back to the vmware
remote console for windows10mast & proceed to step #79
79. Once in the vmware remote console for windows 10mast, keyboard input: Windows+R
80. Type: explorer.exe
81. Keyboard input: Enter to bring up an explorer window
82. Locate the newly mounted vmware tools image as a local disk in the explorer window & double click it - most
likely will be mounted as the D: drive
83. Double click on the mounted drive to open the vmware tools installer directory or run the autorun installer file
automatically
84. If installer runs automatically, select Yes at the prompt to allow making changes to the device from this app
85. If installer not automatically ran, then double click on setup.exe in the D: drive & press Yes to the UAC prompt
86. Wait a moment for the installer window to appear & press Next once given the option to do so
87. Leave settings set to the “Typical” radio button & press “next” again
88. Click on “Install” button
89. Once installer is complete & the finish button appears, click it
90. Then Select the option to restart computer when presented with the dialog to do so
91. Allow the computer to restart & then refer back to steps #16-22 to sign back in again to the desktop
92. Keyboard input: Windows+R
93. Type: explorer.exe C:\disks\
94. Keyboard input: Enter
95. Locate the folder in the new explorer window labeled: “VMwareOSOptimizationTool_…..”
96. Double click this folder
97. Right click on the vmwareosoptimizationtool.exe file in the explorer window & select “Run as Administrator”
98. Once the tool opens, go to the tab labeled “Finalize”
99. Ensure every check box available in the finalize tab is checked & then scroll down to the bottom & click on the
button labeled “Execute” at the bottom right of the window
100. Wait for the process to complete & proceed to step #101 once the computer is restarting
101. Once complete, close the optimization tool
102. Run an elevated command prompt
103. Type: ipconfig /release
104. Type: shutdown -s -t 1
105. Create snapshot - as detailed in other gude titled creating snapshots & recomposing instances
To be finished at a later date
