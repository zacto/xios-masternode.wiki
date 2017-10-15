Welcome to the xios-masternode wiki!

# Requirements
- Machine running Windows operating system.
- Public IP address (note static IP public) for masternode.
- The XIOS client successfully installed the synchronization with the network.
# Implement
>All of command will be put into the console in the wallet client program of XIOS.    
To access the console: The top menu Help -> Debug Windows -> Console. 
  
1.  Create Private Key for masternode and copy it in to text file for setup the XIOS.Conf  
`masternode genkey`   

2.  Create XIOS Account Address and copy it in to text file for checking.  
`getaccountaddress A`   
A is a name of the wallet. 

3.  Back to the main interface of the wallet, check the new wallet name and create the correct address in the RECEIVE

4.  Encryption wallet: Setting -> Encrypt Wallet -> Type the strong password.

5.  Send exactly 1000 XIOS to your newly created wallet (A).

6.  Go to C: \ Users \ {LogonUser} \ AppData \ Roaming \ XIOS \ open the XIOS.conf file with nodepad.
----> {LogonUser}: the current user that you're logon to windows.
----> If you don't see the AppData in the Path C: \ Users \ {LogonUser} \ then go to view menu -> check box `Hidden item and File name extensions`

7.  Open XIOS.conf file to fill in information (create the new one if it's not existed)

>rpcuser = whatever
>
>rpcpassword = whatever
>
>maxconnections = 256
>
>masternode = 1
>
>masternodeprivkey = XXXXXXXXXXXXXXXXXX (enter masternode key created step 1)
>
>masternodeaddr = xxx.xxx.xxx.xxx:37192 (xxx.xxx.xxx.xxx.xxx public masternode IP, :37192 is the connect port)

SAVE file.

Keep the file format is still XIOS.conf

8.  Go to menu Help -> Debug Windows -> Console type command:

`masternode start`

If successful, it will display: successfully started masternode

9. Check your masternode on network by access main interface wallet, Masternode -> XIOS Network.

## Reference commands

`masternode list`

`masternode debug`

`getinfo`

----------------------------

Good luck.

If you find it useful: Donate some @Xios    
2QKUdtBaRu1TH17Gj2ZYgi47gsFS3oTgvV
