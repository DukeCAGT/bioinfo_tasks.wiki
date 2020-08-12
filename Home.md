## Set up Instructions 

### How to Set up VPN

* Use https://software.duke.edu/software-search to search for Cisco AnyConnect Mobility Secure. You will have to login with your credentials to access this website
* Download and install the software
* Once installed, connect to dmvpn.duhs.duke.edu VPN server. (This is under the assumption that access to DUHS VPN has already been granted)
* The next screen will ask for Username and Password, Username and first password would be the NetID and password whereas the second password will be the code from Duo - Multi Factor Authentication.
> Download the Duo Mobile app for your phone. You will need to have the 2-factor authentication enabled in your Duke profile (https://idms-web.oit.duke.edu/portal/). If the authentication fails, please reset your password in the self-service portal and try again.
* This connects to the VPN

### How to Set up HARDAC account

* Open Terminal or Git Bash and type in the command:

  `ssh <net-id>@hardac-login.genome.duke.edu `
* Enter password and you will be able to see the hardac-login prompt
