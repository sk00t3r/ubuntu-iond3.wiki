# Compile iond staking daemon from source. 

### Follow this guide to install the iond daemon wallet on Ubuntu 14.xx, 16.xx, and 17.xx. 
 
Open a Terminal session on your system, the Terminal shortcut on a VPS, or use a SSH client such as PuTTY to connect to your VPS. If your system has less than 2GB RAM it is recommended to create a swap file. If your system has more than 2GB RAM you may skip the swap file creation step. 
 
### Create the swap file: (For systems under 2Gb RAM) 
``fallocate -l 4G /swapfile``  
``chmod 600 /swapfile``  
``mkswap /swapfile``  
``swapon /swapfile``  
``swapon -s  echo "/swapfile none swap sw 0 0" >> /etc/fstab`` 
 
### Install required dependencies: 
``apt-get install software-properties-common build-essential autotools-dev -y``<br>  
``apt-get install autoconf pkg-config libssl-dev libevent-dev -y``<br>
``apt-get install libboost-all-dev libzmq3-dev libtool automake git -y``<br>
 
### Add Bitcoin source: 
``add-apt-repository ppa:bitcoin/bitcoin -y`` 
 
### Update the computer: 
``apt-get update``  

### Not necessarily needed for iond daemon install but good practice after update:  
``apt-get upgrade``  
``apt-get dist-upgrade``  
``apt-get autoremove``  
``reboot`` 

### Install libdb4.8 dependencies: 
``apt-get install libdb4.8-dev libdb4.8++-dev -y`` 
 
### Install libminiupnpc-dev dependencies: 
``apt-get install libminiupnpc-dev -y`` 
 
### Clone the ioncoincore Github repository to your computer: 
``git clone https://github.com/ioncoincore/ion`` 
 
### Change to the ion directory: 
``cd ion`` 
 
### Run autogen: 
``./autogen.sh`` 
 
### Configure: 
``./configure`` 
 
### Compile the daemon wallet: (Depending on your system speed this could take some time.) 
``make``<br> 
``make Install`` 
 
### Start the daemon: 
``iond&`` 
 
### Finished: 
Now the iond daemon is installed and will start to sync the blockchain. The blockchain will need to sync fully before you are able to send or receive your coins. 
 
### Useful ion-cli commands: 
``ion-cli stop`` – stops the iond daemon.<br> 
``ion-cli getinfo`` – shows the iond daemon information.<br> 
``ion-cli help`` – will list the cli commands.<br> 
 
### Important information: 
Make sure to back up you wallet.dat AND private keys upon first use or when creating new wallet addresses. Please note that any Zerocoin (xION) minted with be stored in the wallet.dat file and is not recorded externally on the Blockchain. This guide installs the iond daemon with the default xion minting settings. If you would like to change this you will need to edit the ioncoin.conf file. nano ~/.ioncoin/ioncoin.conf  enablezeromint="n" where 0=False and 1=True. zeromintpercentage="n" where "n" cannot be less than 10. 
 
### Sample ioncoin.conf with staking enabled: 
rpcuser="Any Random Secure Username Here"<br> 
rpcpassword="Any Random Secure Password Here"<br>
rpcallowip=127.0.0.1<br> 
rpcport=12705<br> 
port=12700<br> 
listen=1<br> 
server=1<br> 
staking=1<br> 
daemon=1<br> 
debug=0<br> 
zeromintpercentage=10<br> 
enablezeromint=1<br> 