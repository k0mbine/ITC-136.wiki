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
22. Type clear
23. Type ifconfig (eth0, shows Ethernet connection) my ip address is: 172.31.83.153>>man useradd>>adduser chef