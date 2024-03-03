In this lab I created a classless subnetting scheme for a complex routed network. I found having a spreadsheet of the subnetting scheme before I build the network to be very helpful. I did not have any problems completing the lab. Below is my subnetting scheme:

| Name          | # of hosts | CIDR | Increment | Network Address | First usable host address | Last usable host address | Broadcast address |
| ------------- | ---------- | ---- | --------- | --------------- | ------------------------- | ------------------------ | ----------------- |
| sales         | 1200       | /21  | 2048      | 172.16.0.0      | 172.16.0.1                | 172.16.7.254             | 172.16.7.255      |
| manufacturing | 612        | /22  | 1024      | 172.16.8.0      | 172.16.8.1                | 172.16.11.254            | 172.16.11.255     |
| engineering   | 31         | /26  | 64        | 172.16.12.0     | 172.16.12.1               | 172.16.12.62             | 172.16.12.63      |
| accounting    | 24         | /27  | 32        | 172.16.12.64    | 172.16.12.65              | 172.16.12.94             | 172.16.12.95      |
| hr            | 10         | /28  | 16        | 172.16.12.96    | 172.16.12.97              | 172.16.12.110            | 172.16.12.111     |
| router        | 2          | /30  | 4         | 172.16.12.112   | 172.16.12.113             | 172.16.12.114            | 172.16.12.115                  |
