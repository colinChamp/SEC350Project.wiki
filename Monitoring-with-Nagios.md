To begin monitoring clients with Nagios config files need to be created for each client. 
For this example we will start monitoring our webserver in the DMZ segment of our network.

# Creating a custom config
### System: [Nagios](https://github.com/colinChamp/SEC350Project/wiki/Network-Environment#nagios-host)
#### Creating the file
* All custom config files need to be located in `/usr/local/nagios/etc/objects/`
* First, create a file with the name of the client: ` vim web01-colin.cfg `
* This file first needs to define the host, here is an example
```
define host{
        use                     linux-server
        host_name               web01-colin
        alias                   Web Server
        address                 172.16.50.5
        }
```
* The `use` value exists to tell nagios what premade template fits this host, in this case we chose linux-server as web01 is running CentOS 7
* `host_name` is the hostname of the client machine
* `alias` is what the "normal" name is
* `address` is the IP of the client
* Next lets create the service to check if the host is up using icmp
* The code block is here
```
define service{
        use                             generic-service
        host_name                       web01-colin
        service_description             PING
	check_command			check_ping!100.0,20%!500.0,60%
        }
```
* `use` declares this service as a "generic-service" which is a premade nagios template
* `service_description` is the name that will appear in the web gui
* `check_command` issues what command to run from command.cfg in this case check_ping should be already present by default  
  * `!100.0,20%` means a warning level warning will be issued if the ping takes longer than 100ms or 20% packet loss  
  * `!500.0,60%` means a critical level warning will be issued if the ping takes longer than 500ms or 60% packet loss  
  * These can values can be changed to be anything you want  

#### Applying the config
* Edit `/usr/local/nagios/etc/nagios.cfg` and add the line `cfg_file=/usr/local/nagios/etc/objects/web01-colin.cfg`
![image](https://user-images.githubusercontent.com/47866693/101990943-58970880-3c77-11eb-8dfc-1acc0a163c09.png)  
  * This will tell the nagios server to use the custom config file to monitor web01
* Now before restarting nagios run `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`  
  * This will output a "pre-flight check" that will tell you if anything has errors and where they are
* Provided everything is a-okay run `systemctl restart nagios`

# Allowing remote monitoring
### System: [Nagios](https://github.com/colinChamp/SEC350Project/wiki/Network-Environment#web-server)
Currently, Nagios is only monitoring via icmp packets, in order to increase the capabilities of what we can monitor we can create an ssh connection between the Nagios host and the clients we want to monitor.

#### SSH and plugin setup
* Create a user named nagios on the client to be monitored, this user should have a password
* Create an ssh key pair with the nagios user using `ssh-keygen` DO NOT PASSWORD PROTECT
* Copy to the nagios server using `ssh-copy-id -i /home/nagios/.ssh/id_rsa.pub nagios@172.16.150.14`
* Repeat this process on the nagios server, copying to the client
* Create a folder named plugins on the client `/home/nagios/plugins`
* Copy nagios plugins from the server located in `/usr/local/nagios/libexec/` to the created `/home/nagios/plugins` folder
#### Editing the configs
* Edit `/usr/local/nagios/etc/objects/command.cfg` with to monitor cpu usage on the remote host 
```
define command{
	command_name	check_remote_load
	command_line	$USER1$/check_by_ssh -H $HOSTADDRESS$ -C "/home/nagios/plugins/check_load -w $ARG1$ -c $ARG2$"
	}
```
* Add the following code to your hosts .cfg file
```
define service{
	use				generic-service
	host_name			web01-colin
	service_description		CPU Load
	check_command			check_remote_load!0.5!1.0
	}
```
* Finally confirm it works with `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`
* Provided that returns no errors simply `systemctl restart nagios`

# Nagios on Windows Servers
#### Installing NSClient++
* For nagios to interact with windows servers a user agent needs to be installed.
* The one that is suggested is NSClient++ a client originally built for nagios
* Download the msi to your windows server from [https://www.nsclient.org/download/](https://www.nsclient.org/download/)
* Run the msi installer once downloaded changing a few options
  * Keep as generic install
  * Pick typical install
  * Change Allowed hosts to the nagios servers IP address
  * Change Password to be blank
  * Check Enable nsclient server (check_nt)
* From there install with defaults
#### Configuring NSClient++
* Next we need to configure NSClient to run the commands we want
* The file should be located in `C:/Program Files/NSClient++/nsclient.ini`
* Under the `[/modules]` tag there should be two options we need to change
  * Set `CheckDisk = enabled`
  * Set `CheckSystem = enabled`
* Finally in the Services program restart NSClient++ service to apply these changes
#### Setting up windows.cfg
* Next we will be editing the `windows.cfg` 
* In the `define user{` section edit the following
  * `host_name` to `srv01-colin` or similiar
  * `alias` to `Windows Server` or whatever is preferred
  * `address` to the servers address in this case `172.16.200.5`
* Next in all of the `define service{` sections change the `host_name` to what we set before
* Save the document and edit the main nagios.cfg file
* There should be a line that says `#cgi_file=/usr/local/nagios/etc/objects/windows.cfg` uncomment it by removing the `#` sign
* As always run `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg` to check for errors
* If there are no errors then `systemctl restart nagios`
#### Firewall config
* In the case of our install nagios traffic is crossing the mgmt firewall
* By default communication will be blocked, to fix this add port 12489 on tcp_udp both ways