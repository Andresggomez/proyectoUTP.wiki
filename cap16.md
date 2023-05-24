# 16.4.7 Lab – Configure Network Devices with SSH


Device | Interface | IP Address | Subnet Mask | Default Gateway
-- | -- | -- | -- | --
R1 | G0/0/1 | 192.168.1.1 | 255.255.255.0 | N/A
S1 | VLAN 1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1
PC-A | NIC | 192.168.1.3 | 255.255.255.0 | 192.168.1.1

# Part 1: Configure Basic Device Settings

Configurar topología en el laboratorio 

## Step 2: Initialize and reload the router and switch.

**Switch**
```
en
conf t
delete flash:vlan.dat
erase startup-config
reload
```

**Router**
```
en
conf t
erase startup-config
reload
```

## Step 3: Configure the router.

**a. Console into the router and enable privileged EXEC mode.**

router> ```enable```

**b. Enter configuration mode.**

router# ```configure terminal```

**c. Disable DNS lookup to prevent the router from attempting to translate incorrectly entered commands as though they were host names.**

router(config)# ```no ip domain-lookup```

**d. Assign class as the privileged EXEC encrypted password.**

router(config)# ```enable secret class```

**e. Assign cisco as the console password and enable login.**

router(config)# ```line console 0```

router(config-line)# ```password cisco```

router(config-line)# ```login```

**f. Assign cisco as the VTY password and enable login.**

router(config)# ```line vty 0 15```

router(config-line)# ```password cisco```

router(config-line)# ```login```

router(config-line)# ```exit```

**g. Encrypt the plaintext passwords.**

router(config)# ```service password-encryption```

**h. Create a banner that will warn anyone accessing the device that unauthorized access is prohibited.**

router(config)# ```banner motd $ Authorized Users Only! $```

**i. Configure and activate the G0/0/1 interface on the router using the information contained in the Addressing Table.**

router(config)# ```interface g0/0/1```

router(config-if)# ```ip address 192.168.1.1 255.255.255.0```

router(config-if)# ```no shutdown```

router(config-if)# ```end```

**j. Save the running configuration to the startup configuration file.**

router# ```copy running-config startup-config```

## Step 4: Configure PC-A.

**a. Configure PC-A with an IP address and subnet mask.**
**b. Configure a default gateway for PC-A.**
![ipconfig-PC-A](https://github.com/Andresggomez/proyectoUTP/assets/53285339/910e4e77-8176-4bac-b04a-cbf67785f57d)


## Step 5: Verify network connectivity.
Ping R1 from PC-A. If the ping fails, troubleshoot the connection.
![pingfail-PC-A](https://github.com/Andresggomez/proyectoUTP/assets/53285339/5dee12d1-bc04-49b9-aa27-91e9f1e68e23)

# Part 2: Configure the Router for SSH Access

## Step 1: Configure device authentication.

**a. Configure device name.**

router(config)# ```hostname R1```

**b. Configure the domain for the device.**

R1(config)# ```ip domain-name midominio.com```

## Step 2: Configure the encryption key method.

R1(config)#```crypto key generate rsa general-keys modulus 1024```

## Step 3: Configure a local database username.

Configure a username using admin as the username and **Adm1nP@55** as the password.

R1(config)# ```username admin secret Adm1nP@55```

## Step 4: Enable SSH on the VTY lines.
**a. Enable Telnet and SSH on the inbound VTY lines using the transport input command.**

R1(config)# ```line vty 0 15```

R1(config-line)# ```transport input ssh```

**b. Change the login method to use the local database for user verification.**

R1(config-line)# ```login local```

R1(config-line)# ```end```

## Step 5: Save the running configuration to the startup configuration file.

R1# ```copy running-config startup-config```


***
```
enable
configure terminal
no ip domain-lookup
enable secret class
line console 0
password cisco
login
line vty 0 15
password cisco
login
exit
service password-encryption
banner motd $ Authorized Users Only! $
interface g0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
end
copy running-config startup-config

conf t
hostname R1
ip domain-name midominio.com
crypto key generate rsa general-keys modulus 1024

username admin secret Adm1nP@55
line vty 0 15
transport input ssh
login local
end
copy running-config startup-config
```
***

## Step 6: Establish an SSH connection to the router.
**a. Start Tera Term from PC-A.**

**b. Establish an SSH session to R1. Use the username admin and password **Adm1nP@55**. You should be able to establish an SSH session with R1.**

# Part 3: Configure the Switch for SSH Access

In Part 3, you will configure the switch to accept SSH connections. After the switch has been configured, establish an SSH session using Tera Term.

## Step 1: Configure the basic settings on the switch.

**a. Console into the switch and enable privileged EXEC mode.**

switch> ```enable```

**b. Enter configuration mode.**

switch# ```configure terminal```

**c. Disable DNS lookup to prevent the router from attempting to translate incorrectly entered commands as though they were host names.**

switch(config)# ```no ip domain-lookup```

**d. Assign class as the privileged EXEC encrypted password.**

switch(config)# ```enable secret class```

**e. Assign cisco as the console password and enable login.**

switch(config)# ```line console 0```

switch(config-line)# ```password cisco```

switch(config-line)# ```login```

**f. Assign cisco as the VTY password and enable login.**

switch(config)# ```line vty 0 15```

switch(config-line)# ```password cisco```

switch(config-line)# ```login```

**g. Encrypt the plain text passwords.**

switch(config)# ```service password-encryption```

**h. Create a banner that will warn anyone accessing the device that unauthorized access is prohibited.**

switch(config)# ```banner motd $ Authorized Users Only! $```

**i. Configure and activate the VLAN 1 interface on the switch according to the Addressing Table.**

switch(config)# ```interface vlan 1```

switch(config-if)# ```ip address 192.168.1.11 255.255.255.0```

switch(config-if)# ```no shutdown```

**j. Save the running configuration to the startup configuration file.**

Switch# ```copy running-config startup-config```

## Step 2: Configure the switch for SSH connectivity.
Use the same commands that you used to configure SSH on the router in Part 2 to configure SSH for the switch.

**a. Configure the device name as listed in the Addressing Table.**

switch(config)# ```hostname S1```

**b. Configure the domain for the device.**

S1(config)# ```ip domain-name midominio.com```

**c. Configure the encryption key method.**

S1(config)#```crypto key generate rsa general-keys modulus 1024```

**d. Configure a local database username.**

S1(config)# ```username admin secret Adm1nP@55```

**e. Enable Telnet and SSH on the VTY lines.**

S1(config)# ```line vty 0 15```

S1(config-line)# ```transport input ssh```

**f. Change the login method to use the local database for user verification.**

S1(config-line)# ```login local```

S1(config-line)# ```end```

***
```
enable
configure terminal
no ip domain-lookup
enable secret class
line console 0
password cisco
login
exit

line vty 0 15
password cisco
login
exit
service password-encryption
banner motd $ Authorized Users Only! $

interface vlan 1
ip address 192.168.1.11 255.255.255.0
no shutdown
exit 
ip default-gateway 192.168.1.1
end
copy running-config startup-config

conf t
hostname S1
ip domain-name midominio.com
crypto key generate rsa general-keys modulus 1024

username admin secret Adm1nP@55
line vty 0 15
transport input ssh
login local
end
```
***

## Step 3: Establish an SSH connection to the switch.
Start Tera Term from PC-A, and then SSH to the SVI interface on S1.

Are you able to establish an SSH session with the switch?
Sí. SSH se puede configurar en el router 1 usando los mismos comandos que se usaron en el Switch.

Part 4: SSH From the CLI on the Switch
The SSH client is built into the Cisco IOS and can be run from the CLI. In Part 4, you will SSH to the router from the CLI on the switch.
![sshs1-r1](https://github.com/Andresggomez/proyectoUTP/assets/53285339/3d99e43b-a57b-407c-bed5-2ee6c5bc8490)
***

**Question: What versions of SSH are supported from the CLI?**
```
S1>ssh -v ?
  1  Protocol Version 1
  2  Protocol Version 2
```

### Reflection Question
**How would you provide multiple users, each with their own username, access to a network device?**

si se puede configurar cuentas de usuario individuales en el dispositivo y permitir que cada usuario se autentique de manera segura utilizando SSH. Aquí hay un ejemplo de cómo hacerlo:


R1(config)#``` username usuario1 privilege 15 secret contraseña1```
R1(config)# ```username usuario2 privilege 15 secret contraseña2```

Reemplaza "usuario1" y "usuario2" con los nombres de usuario que deseas asignar y "contraseña1" y "contraseña2" con las contraseñas correspondientes para cada usuario. El nivel de privilegio "15" asigna privilegios de administrador.