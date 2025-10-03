## DOCUMENTATION OF PROJECT 1

#Update a list of packages in package manager

`sudo apt update`
 
#Run apache2 package installation

`sudo apt install apache2`

#To verify that apache2 is running as a Service in our OS, use following command

`sudo systemctl status apache2`

![Apache-Status](./images_project1/Apache2_status.PNG)

*Our server is running and we can access it locally and from the Internet (Source 0.0.0.0/0 means ‘from any IP address’).*

#First, let us try to check how we can access it locally in our Ubuntu shell, run:

 `curl http://localhost:80`

OR

 `curl http://127.0.0.1:80`

#Open a web browser of your choice and try to access following url

[Apache page](http://<Public-IP-Address>:80)

![Apache-Page](./images_project1/Apache-page.PNG)

---

### INSTALLING MYSQL

`sudo apt install -y mysql-server`

#When the installation is finished, log in to the MySQL console by typing:

 `sudo mysql`

*This will connect to the MySQL server as the administrative database user root, which is inferred by the use of sudo when running this command. You should see output like this:*

![MySql-page](./images_project1/mysql-page.PNG)

#To exit the MySQL console, type:

`mysql> exit`

---
### INSTALLING PHP

*You have Apache installed to serve your content and MySQL installed to store and manage your data. PHP is the component of our setup that will process code to display dynamic content to the end user. In addition to the php package, you’ll need php-mysql, a PHP module that allows PHP to communicate with MySQL-based databases. You’ll also need libapache2-mod-php to enable Apache to handle PHP files. Core PHP packages will automatically be installed as dependencies.*

#To install these 3 packages at once, run:

`sudo apt install php libapache2-mod-php php-mysql`

#Once the installation is finished, you can run the following command to confirm your PHP version:

`php -v`

![php-version](./images_project1/php-version.PNG)

---

### CREATING A VIRTUAL HOST FOR YOUR WEBSITE USING APACHE

*In this project, you will set up a domain called projectlamp, but you can replace this with any domain of your choice.
Apache on Ubuntu 20.04 has one server block enabled by default that is configured to serve documents from the /var/www/html directory. 
We will leave this configuration as is and will add our own directory next next to the default one.*

#Create the directory for projectlamp 
using ‘mkdir’ command as follows:

`sudo mkdir /var/www/projectlamp`

#Next, assign ownership of the directory with your current system user:

 *sudo chown -R $USER:$USER /var/www/projectlamp*

 *Then, create and open a new configuration file in Apache’s sites-available directory using your preferred command-line editor. Here, we’ll be using vi or vim (They are the same by the way):*

`sudo vi /etc/apache2/sites-available/projectlamp.conf`

*This will create a new blank file. Paste in the following bare-bones configuration by hitting on i on the keyboard to enter the insert mode, and paste the text:*

![projectLampConfig](./images_project1/projectLamp-config.PNG)

#You can use the ls command to show the new file in the sites-available directory

`sudo ls /etc/apache2/sites-available`

#You will see something like this;

![h](./images_project1/sites-available.PNG)

#You can now use a2ensite command to enable the new virtual host:

`sudo a2ensite projectlamp`

*You might want to disable the default website that comes installed with Apache. This is required if you’re not using a custom domain name, because in this case Apache’s default configuration would overwrite your virtual host.*

 #To disable Apache’s default website use a2dissite command, type:

`sudo a2dissite 000-default`

#To make sure your configuration file doesn’t contain syntax errors, run:

`sudo apache2ctl configtest`

#Finally, reload Apache so these changes take effect:

`sudo systemctl reload apache2`

*Your new website is now active, but the web root /var/www/projectlamp is still empty. Create an index.html file in that location so that we can test that the virtual host works as expected:*

`sudo echo 'Hello LAMP from hostname' $(curl -s http://169.254.169.254/latest/meta-data/public-hostname) 'with public IP' $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4) > /var/www/projectlamp/index.html`

#Now go to your browser and try to open your website URL using IP address:

[projectLamp site](http://<Public-IP-Address>:80)

---

### ENABLE PHP ON THE WEBSITE

*With the default DirectoryIndex settings on Apache, a file named index.html will always take precedence over an index.php file. This is useful for setting up maintenance pages in PHP applications, by creating a temporary index.html file containing an informative message to visitors. Because this page will take precedence over the index.php page, it will then become the landing page for the application. Once maintenance is over, the index.html is renamed or removed from the document root, bringing back the regular application page.*

#In case you want to change this behavior, you’ll need to edit the /etc/apache2/mods-enabled/dir.conf file and change the order in which the index.php file is listed within the DirectoryIndex directive:

`sudo vim /etc/apache2/mods-enabled/dir.conf`

![Mods-Enabled](./images_project1/mods-enabled.PNG)

*After saving and closing the file, you will need to reload Apache so the changes take effect:
sudo systemctl reload apache2
Finally, we will create a PHP script to test that PHP is correctly installed and configured on your server.
Now that you have a custom location to host your website’s files and folders, we’ll create a PHP test script to confirm that Apache is able to handle and process requests for PHP files.*

#Create a new file named index.php inside your custom web root folder:

`vim /var/www/projectlamp/index.php`

#This will open a blank file. Add the following text, which is valid PHP code, inside the file:

`<?php
phpinfo();`

#When you are finished, save and close the file, refresh the page and you will see a page similar to this:

![php-info](./images_project1/php-info.PNG)

*After checking the relevant information about your PHP server through that page, it’s best to remove the file you created as it contains sensitive information about your PHP environment -and your Ubuntu server. You can use rm to do so:*

`sudo rm /var/www/projectlamp/index.php`
