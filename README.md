Apache Web Server Configuration 

Project Overview

This project demonstrates the installation and configuration of an Apache Web Server using Ubuntu on Windows Subsystem for Linux (WSL).

Tools Used

- Windows 10
- WSL 2
- Ubuntu Linux
- Apache2 Web Server
- HTML
- VS Code

1. Environment Setup

Installed WSL and Ubuntu on Windows.

Updated Ubuntu packages:

sudo apt update
sudo apt upgrade -y

2. Apache Installation

Installed Apache2:

sudo apt install apache2 -y

Started Apache:

sudo service apache2 start

Checked Apache status:

sudo service apache2 status

3. Created First Website

Created the HTML file:

sudo nano /var/www/html/index.html

Added a basic HTML page with a welcome message.

Tested the website:

curl localhost

4. Created Second Website

Created a directory:

sudo mkdir -p /var/www/website2

Created the second website's HTML file:

sudo nano /var/www/website2/index.html

Added a welcome message to the second website.

5. Apache Virtual Host Configuration

Created the Virtual Host configuration:

sudo nano /etc/apache2/sites-available/website2.conf

Configured:

- ServerName: website2.local
- DocumentRoot: /var/www/website2

Enabled the website:

sudo a2ensite website2.conf

Added the local hostname mapping in "/etc/hosts":

127.0.0.1 website2.local

6. Configuration Testing

Checked Apache configuration:

sudo apache2ctl configtest

Checked Virtual Host configuration:

sudo apache2ctl -S

7. Website Testing

Tested the first website:

curl localhost

Tested the second website:

curl -H "Host: website2.local" http://127.0.0.1

Both websites were tested using curl.

8. Screenshots

The following screenshots demonstrate the project:

1. Apache installation and version
2. Apache service status
3. Apache configuration test
4. First website output
5. Second website output
6. Virtual Host configuration

9. Learning Outcomes

- Learned to use Linux commands through Ubuntu.
- Installed and configured Apache2.
- Created HTML web pages.
- Configured Apache Virtual Hosts.
- Tested websites using curl.
- Learned basic Apache server management.

Conclusion

Successfully installed and configured an Apache Web Server using Ubuntu on WSL. Created two websites and configured a Virtual Host to serve the second website.

