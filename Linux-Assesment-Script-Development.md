I am attempting to make a scripts to almost fully automate my linux assesment
All my testing is done on my mac using rocky linux v9.
I installed nano and configured line numbers just for my ease.
Created a snapshot right after.

The first area I will focus on is the inital machine setup.

1. Changing the hostname
To change the hostname I had to replace the hostname in the /etc/hosts using the bash commands\n
After some research I found the sed command allowing me to do just that.

2. Change IP Info
Using ip addr add I can add the ip and subnet mask.\n
Using ip route I can added the default gateway

I have compiled both of those into a file called setup_network.sh stored in my github\n


The next thing I need to script is setting up http


To secure my installing of Maria db I needed to pass HERE documents. This is because the mysql_secure_installtation
