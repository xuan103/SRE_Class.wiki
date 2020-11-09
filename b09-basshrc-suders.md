# b09-basshrc-suders

alias : 設置指令的別名

bigred@us1804s:~$ alias dir='ls -lah '
bigred@us1804s:~$ dir
total 124K
drwxr-xr-x  7 bigred bigred 4.0K Jun  6 15:16 .
drwxr-xr-x 14 root   root   4.0K Jun  6 06:35 ..
-rw-------  1 bigred bigred 6.3K Jun  6 10:33 .bash_history
-rw-r--r--  1 bigred bigred  220 May 27 14:34 .bash_logout
-rwxr-xr-x  1 bigred bigred 3.8K May 30 15:52 .bashrc
drwx------  2 bigred bigred 4.0K May 27 14:43 .cache
drwx------  3 bigred bigred 4.0K May 27 14:43 .gnupg
drwxrwxr-x  3 bigred bigred 4.0K May 27 16:41 .local
-rw-r--r--  1 bigred bigred  807 May 27 14:34 .profile
.

bigred@gw:~$ alias cls='clear '
bigred@gw:~$cls
bigred@gw:~$ alias ping='ping -c 3'
bigred@gw:~$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=58 time=5.05 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=58 time=6.51 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=58 time=4.40 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 4.403/5.322/6.511/0.881 ms
bigred@gw:~$ alias by='exit'
bigred@gw:~$ by


~/.bashrc

什麼是bashrc配置文件？

bash 在每次啟動時都會自動載入 .bashrc 配置文件中的內容，
這個 .bashrc 隱藏配置文件可以在每個用戶的家目錄中找到，
它用於保存和加載不同用戶的終端首選項和環境變量。
.bashrc’則每次開啟新的終端時，都要被讀取。
通過 .bashrc 配置文件對命令進行自定義，
可快速通過用戶自定義的命令
寫入命令的別名「Aliases」，
以使用更短或替代名稱的引用命令，
來執行帶參數的命令甚至腳本。
這對經常使用終端來執行特定命令的用戶來說
可以大大節省時間並提高效率
修改.bashrc可以改變環境變數PATH、別名alias和提示符。


如何編輯bashrc配置文件？

nano ~/.bashrc
如果 .bashrc 文件是空的，
沒關係，你可以自行手動寫入內容。


nano  ~/.bashrc

alias  by=‘poweroff’
alias ping=‘ping –c 4 ‘
alias dir=‘ls –alh ‘

$Logout
$login

練習.bashrc加上以下內容

alias  dir='ls -alh '
alias  ping='ping -c 4 '
alias  by='poweroff‘
alias  cls=‘clear’

alias是一個別名。你可以在該配置檔案中新增自己風格的別名，如“alias ll=’ls -l’”，只需要在終端中輸入“ll”就實現了“ls -l”的功能。還可以新增其他語句，隨自己喜好。


NOPASSWD

sudo 不需要問密碼

sudo nano /etc/sudoers

%sudo   ALL=(ALL:ALL) NOPASSWD:ALL

寫錯  剛安裝好的帳號沒有sudo權限了-重新安裝

sudo nano /etc/sudoers

# User privilege specification
root    ALL=(ALL:ALL) ALL
# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL
# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL
# See sudoers(5) for more information on "#include" directives:
#includedir /etc/sudoers.d

%sudo   ALL=(ALL:ALL) ALL
改成

%sudo   ALL=(ALL:ALL) NOPASSWD:ALL

練習-總安裝

1.Vmware workstation player 安裝Ubunto server 20.04
2.Linux 
翻新套件清單
升級
3.Linux 要能執行以下命令
tree
ifconfig
nmap
3.登入後具備
cls相當 clear
ping相當ping –c 3 
dir相當ls –alh 
byby相當 poweroff


4.sudo 不需要問密碼
5.安裝時帳號bigred；帳號及密碼皆為bigred
建立一個帳號guset ；帳號及密碼皆為guest；沒有sudo權限
建立一個帳號goodman；帳號及密碼皆為goodman； 沒有sudo權限，shell使用sh 
建立一個帳號bigboss；帳號及密碼皆為bigboss； 有sudo權限














































































