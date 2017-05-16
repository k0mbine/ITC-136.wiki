**How to set up an ssh server and add users**
1. Type sudo su into command line
2. Hit enter
3. Type cd /etc/ssh
4. Hit enter
5. Type ls –l
6. Hit enter (If you see a sshd_config file, skip to step 14)
7. Type apt-get install open ssh-server
8. Hit enter
9. Wait for files to download
10. Type y to continue
11. Hit enter
12. Type ls –l to make sure you have it installed
13. Hit enter
14. cp sshd_config sshd_config.orig (to copy)
15. Type vim sshd_config (if you have not installed vim type apt-get install vim)
16. Hit enter
17. Get to line #52, press x
18. Hit esc and type :wq 
19. Hit enter
20. Type systemctl restart sshd
21. Hit enter
23. Type ifconfig (ip address is in the eth0 section, and should be displayed after "inet addr:") my ip address is: 172.31.83.183
24. Type adduser followed by the name of your choice (ex. adduser jacob)
25. Hit enter
26. When prompted, enter a password
27. Hit enter
28. Enter user information or leave them blank (hit enter until you are prompted again)
29. Type y to confirm the info you entered is correct
30. Hit enter

**How I login to an added user using putty**
1. Open putty
2. For "Host Name (or IP address)", enter the IP address you got from your group member
3. Make sure "SSH" is ticked and click "Open"
4. A console has opened, after "login as:" type the name of the user associated with the IP address you entered
5. Hit enter
6. Type the password the user gave you
