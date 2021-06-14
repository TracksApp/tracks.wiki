<p>This is based on the previous installation guides (from where I shamelessly copy and paste several parts)</p>
<p>
  Don't forget in case you need some help to consult/write in the users group :<br/>
<a href="https://groups.google.com/g/tracksapp">https://groups.google.com/g/tracksapp</a>
</p>
<p>
  <br/>
</p>
<p>I wrote the solutions for the problems I found during my installation but don't worry you will find new ones...</p>
<p>For this guide I assume</p>
<p> - you have a fresh Ubuntu 20.10 installation.</p>
<p> - Tracks will be served by Phusion Passenger through Apache in a subdir of its own.</p>
<p> - MySQL will be used for the database.</p>
<p>
  <br/>
</p>
<p>it is not the best practice... but normally I do</p>
<blockquote>
  <p>&gt;sudo -i</p>
</blockquote>
<p>at the beginning to avoid all the sudos during the installation</p>
<h3>Install LAMP</h3>
<p>LAMP = Linux, Apache, MySQL, PHP</p>
<p>We'll just install Apache and MySQL</p>
<blockquote>&gt;apt install apache2<br/> 
&gt;apt install mysql-server<br/> 
&gt;apt install mysql-client<br/>
<br/>
&gt;systemctl enable apache2.service<br/>
&gt;systemctl enable mysql<br/>
&gt;systemctl start mysql.service</blockquote>
<p>The last three lines set to automatically start Apache web server and MySQL database server when you boot and starts the MySQL (Apache is still off). For more information see [[Apache tips]] and [[MySQL tips]]</p>
<h3>MySQL - change the default of default_authentication_plugin</h3>
<p>Follow the instruction at [[MySQL tips#mysql---change-the-default-of-default_authentication_plugin]] to change the default authentication used by MySQL. Because Tracks uses <i>mysql_native_password</i> strategy which is not anymore the default one.</p>
<h3>Install Ruby</h3>
<p>Tracks requires Ruby 2.5 or greater. At the time of this guide the installed version was 2.7.1</p>
<p>Install the following packages</p>
<blockquote>
&gt;apt install unzip<br/>
&gt;apt install zlib1g-dev<br/>
&gt;apt install ruby<br/>
&gt;apt install rubygems<br/>
&gt;apt install bundler<br/>
&gt;apt install thin<br/>
&gt;apt install build-essential<br/>
&gt;apt install libapache2-mod-passenger<br/>
&gt;apt install libssl-dev<br/>
&gt;apt install libpq-dev<br/>
&gt;apt install libxml2-dev<br/>
&gt;apt install libxslt-dev<br/>
&gt;apt install libsqlite3-dev<br/>
<br/>
# if you use MySQL database<br/>
&gt;apt install libmysqlclient-dev<br/>
<br/>
#if you use Maria database<br/>
&gt;apt install libmariadbd-dev # for de server, the last letter d means demon<br/>
&gt;apt install libmariadb-dev # for the client<br/>
</blockquote>
  <p>
<br/>
  </p>
<p>Just for informative purpose I noted down also the dependent packages which are automatically installed. This is handy to track problems due to missing packages on dependencies broken due to updates/upgrades</p>
&gt;apt install rubygems<br/>
#  forces<br/>
#  &gt;apt install ruby2.7<br/>
#  &gt;apt install fonts-lato<br/>
#  &gt;apt install libruby2.7<br/>
#  &gt;apt install rake<br/>
#  &gt;apt install ruby-minitest<br/>
#  &gt;apt install ruby-net-telnet<br/>
#  &gt;apt install ruby-power-assert<br/>
#  &gt;apt install ruby-test-unit<br/>
#  &gt;apt install ruby-xmlrpc<br/>
#  &gt;apt install rubygems-integration<br/>
#  and suggests<br/>
#  &gt;apt install ri<br/>
#  &gt;apt install ruby-dev<br/>
<br/>
&gt;apt install bundler<br/>
#  forces<br/>
#  &gt;apt install libgmp-dev<br/>
#  &gt;apt install libgmpxx4ldbl<br/>
#  &gt;apt install ruby-bundler<br/>
#  &gt;apt install ruby-connection-pool<br/>
#  &gt;apt install ruby-dev<br/>
#  &gt;apt install ruby-molinillo<br/>
#  &gt;apt install ruby-net-http-persistent<br/>
#  &gt;apt install ruby-thor<br/>
#  &gt;apt install ruby2.7-dev<br/>
#  &gt;apt install ruby2.7-doc<br/>
#  and suggests<br/>
#  &gt;apt install gmp-doc<br/>
#  &gt;apt install libgmp10-doc<br/>
#  &gt;apt install libmpfr-dev<br/>
<br/>
&gt;apt install thin<br/>
#  forces<br/>
#  &gt;apt install ruby-daemons<br/>
#  &gt;apt install ruby-eventmachine<br/>
<br/>
&gt;apt install libapache2-mod-passenger<br/>
#  forces<br/>
#  &gt;apt install passengerrake time:zones:local<br/>
#  &gt;apt install ruby-rack<br/>
#  and suggests<br/>
#  &gt;apt install nodejs<br/>
#  &gt;apt install passenger-doc<br/>
#  &gt;apt install rails<br/>
<h3>Fix bundler</h3>
<p>Unfortunately bundler is broken in the actual Ubuntu/Debian distribution. Follow the instructions at 
[[Ubuntu bundler broken due to ruby thor dependency - explanation and workaround]] to fix it.</p>
<h3>Install Tracks</h3>
<p>you can download a selected release from <a href="https://github.com/TracksApp/tracks/releases/">https://github.com/TracksApp/tracks/releases/</a>
</p>
<p>For this guide I will copy directly the files from the git repository.</p>
<p>go to the directory /var/www where Apache2 expects to have the websites (in Ubuntu, Debian flavors)</p>
<blockquote>
  <p>&gt;cd /var/www</p>
  <p>&gt;git clone https://github.com/TracksApp/tracks.git
  </p>
</blockquote>
<p>this will create the directory <strong>tracks</strong> and download the files from the github repository</p>
<h3>Configure the parameter files</h3>
<p>create the configuration file database.yml from the file database.yml.tmpl</p>
<p>create the configuration file site.yml from the file site.yml.tmpl</p>
<p>from inside the <strong>tracks</strong> directory</p>
<blockquote>
  <p>&gt;cp ./config/database.yml.tmpl ./config/database.yml</p>
  <p>&gt;cp ./config/site.yml.tmpl ./config/site.yml</p>
</blockquote>
<h4>edit the content of database.yml</h4>
<p>you can use the nano text editor</p>
<blockquote>
&gt;nano database.yml
</blockquote>
<p>Normally you edit only the "production" section</p>
<p>the words in <b>bold</b> are the names you need to choose for the database, the user and password. This must match what you later use when manually create the database.</p>
<p>The adapter <strong>mysql2</strong> is the one for MySQL or MariaDB</p>
<blockquote>
production:<br/>
  adapter: mysql2<br/>
  database: <b>tempe</b><br/>
  encoding : utf8<br/>
  host: localhost<br/>
  username: <b>daniel</b><br/>
  password: <b>DaNiElPsW</b><br/>
</blockquote>
<h4>edit the content of site.yml</h4>
<p>you can use the nano text editor</p>
<blockquote>
&gt;nano site.yml
</blockquote>
<p>Choose a new secret token and set the correct time zone</p>
<blockquote>
secret_token: '<b>change-me</b>'<br/>
time_zone: '<b>UTC</b>'<br/>
admin_email : <b>my.email@domain.com</b><br/>
</blockquote>
<p>If you intend to use Tracks behind a web server or reverse proxy with https enabled, ensure to set force_ssl option to true.</p>
<p>
  <br/>
</p>
<p>For the time zone setting you can use the command</p>
<blockquote>
<s>&gt;rake --rakefile=/var/www/tracks/Rakefile time:zones:local</s><br/>
&gt;bundle exec rake time:zones:local
</blockquote>
<p>to see all available timezones on your machine (you will be able to run this only after the installation of the 'gems' that takes place below)</p>
<h3>Adjust owner and owner group for the downloaded files</h3>
<p>All the files should be owned by the user ''www-data'' which is the user that runs Apache.</p>
<p>To set the owner and the owner group of all the files to www-data, at /var/www execute</p>
<blockquote>
&gt;chown -R www-data:www-data <strong>tracks</strong>
</blockquote>
<p>then you need to set the access rights, the simplest way is at /var/www execute</p>
<blockquote>
&gt;chmod -R 777 <strong>tracks</strong>
</blockquote>
<p>later once you have all running you can correctly set</p>
<blockquote>
&gt; find /var/www/tracks -type d -exec chmod 700 '{}' \;<br/>
&gt; find /var/www/tracks -type f -exec chmod 600 '{}' \;<br/>
&gt; find /var/www/tracks/script -type f -exec chmod 700 '{}' \;
</blockquote>
<p>The ''find'' and ''chmod'' commands will set permissions as ''700'' for all directories and files inside the ''script'' directory.</p>
<p>All other files will have permissions set to ''600''.</p>
<h3>Manually create the database</h3>
<p>You need to create a database and database-user to use with Tracks, in this guide the name of the database is <strong>tempe</strong>, we create a user <strong>daniel</strong> with a password <strong>DaNiElPsW</strong> with all privileges to access the database</p>
<blockquote>
&gt;mysql -u root -p<br/>
mysql&gt; CREATE DATABASE <em> <strong>tempe</strong> </em> CHARACTER SET UTF8;<br/>
mysql&gt; CREATE USER <strong>daniel</strong>@localhost IDENTIFIED WITH mysql_native_password BY '<strong>DaNiElPsW</strong>';<br/>
mysql&gt; GRANT USAGE ON *.* TO daniel@localhost;<br/>
mysql&gt; GRANT ALL PRIVILEGES ON <em> <strong>tempe</strong> </em>.* TO daniel@localhost;<br/>
mysql&gt; GRANT GRANT OPTION ON <em> <strong>tempe</strong> </em>.* TO daniel@localhost;  # Enables you to grant to or revoke from other users those privileges that you yourself possess.<br/>
mysql&gt;quit;
</blockquote>
<p>Note: for the dump of the database (using mysqldump) you need to add the <strong>global</strong> PROCESS privilege to the user running the command</p>
<blockquote>
mysql&gt;GRANT PROCESS ON *.* TO daniel@localhost;
</blockquote>
<p>you can use the following to verify that the database and the user were created</p>
<blockquote>
mysql&gt; SHOW DATABASES;<br/>
mysql&gt; SELECT User FROM mysql.user;<br/>
mysql&gt; quit
</blockquote>
<p>if needed you can restart the MySQL service</p>
<blockquote>
  <p>&gt;systemctl restart mysql.service</p>
</blockquote>
<p>you can use the following to check that MySQL is running ok</p>
<blockquote>
  <p>&gt;systemctl status mysql.service</p>
</blockquote>
<p>to explicitly change an already existent user to use mysql_native_password you can use these commands</p>
<blockquote>
  <p>mysql&gt; ALTER USER 'daniel'@'localhost' IDENTIFIED WITH mysql_native_password BY 'DaNiElPsW';</p>
  <p>mysql&gt; FLUSH PRIVILEGES;</p>
</blockquote>
<h3>Install the required Ruby libraries known as ‘gems’</h3>
<p>The Bundler tool makes it easy to install all the gems that Tracks needs, and ensures that they are all the correct versions.</p>
<p>go to the directory where you installed Tracks and run</p>
<blockquote>
&gt;cd /var/www/tracks<br/>
&gt;bundle config set without 'development test sqlite'<br/>
&gt;bundle install
</blockquote>
<p>This can take some time depending on the speed of your internet connection and the speed of the system you are installing Tracks on.</p>
<p>later in time you can update with</p>
<blockquote>
&gt;bundle update
</blockquote>
<h3>Populate database</h3>
<p>This will set up your database with the required structure to hold Tracks data.</p>
<p>going to the directory where Tracks is installed run</p>
<blockquote>
&gt;cd /var/www/tracks<br/>
<s>&gt;rake --rakefile=/var/www/tracks/Rakefile db:migrate RAILS_ENV=production</s><br/>
&gt;bundle exec rake db:migrate RAILS_ENV=production
</blockquote>
<p>If you get the error : "ExecJS::RuntimeUnavailable: Could not find a JavaScript runtime", that means that yourJavaScript runtime has lost its magic or you don't have a JavaScript runtime installed.</p>
<p>When we installed "libapache2-mod-passenger" it suggested to install "nodejs"; so just install (or re-install) it."</p>
<blockquote>
>apt install nodejs
</blockquote>

<h3>Precompile assets</h3>
<p>Static assets (images, stylesheets, and javascript) need to be compiled in order for them to work correctly with the new asset pipeline feature in Rails.</p>
<p>going to the directory where Tracks is installed run</p>
<blockquote>
&gt;cd /var/www/tracks<br/>
<s>&gt;rake --rakefile=/var/www/tracks/Rakefile assets:precompile RAILS_ENV=production</s><br/>
&gt;bundle exec rake assets:precompile RAILS_ENV=production
</blockquote>
<h3>Run Apache</h3>
<h4>Enable module rewrite</h4>
<blockquote>&gt;a2enmod rewrite</blockquote>
<h4>Activate the new configuration</h4>
<blockquote>&gt;systemctl restart apache2</blockquote>
<p>you can check the status, to see that up to here everything is ok, with</p>
<blockquote>
&gt;systemctl status apache2.service<br/>
&gt;journalctl -xe
</blockquote>
<p>if apache was installed correctly and is running go with your browser to http://localhost you should see the Apache webserver page.</p>
<p>For more information see [[Apache tips]]</p>
<h3>Setup Apache to run your website</h3>
<p>at /etc/apache2/sites-available/ create the file tracks.conf</p>
<p>you can make a copy from 000-default.conf</p>
<p>Note:</p>
<p>The default/standard port for http is 80. As I already have a web site running on port 80 the next common choice is to use port 8080 where in my case is running a VNC then finally I selected the port 8079</p>
<p>If you go for the standard port 80 you need to use 80 where I refer to 8079 and you need to remove the symbolic link "000-default.conf" in /etc/apache2/sites-enabled to have only your Tracks web "enabled" and running for port 80.</p>
<p>
  <br/>
</p>
<p>Just for information the use of libapache2-mod-passenger makes Passenger in Apache to auto-detect the rails app</p>
<p>
  <br/>
</p>
<p>edit your website configuration file</p>
<blockquote>
&gt;nano /etc/apache2/sites-available/tracks.conf
</blockquote>
<p>------------</p>
<blockquote>
&lt;VirtualHost *:8079&gt;<br/>
    ServerName tracks.local<br/> <br/>
    DocumentRoot /var/www/tracks/public<br/>
    AcceptPathInfo on<br/> <br/>
    ErrorDocument 403 "&lt;h1&gt;Site update in progress. Check back in a few minutes.&lt;/h1&gt;"<br/>
 <br/>
    &lt;Directory /var/www/tracks/public&gt;<br/>
       Require all granted<br/>
       AllowOverride All<br/>
    &lt;/Directory&gt;<br/>
 <br/>
    ## Logging<br/>
    ErrorLog "/var/log/apache2/tracks_error.log"<br/>
    ServerSignature Off<br/>
    CustomLog "/var/log/apache2/tracks_access.log" combined<br/>
&lt;/VirtualHost&gt;
</blockquote>
<p>------------</p>
<p>now edit the file /etc/apache2/ports.conf and add the Listen for port 8079</p>
<blockquote>
&gt;nano /etc/apache2/ports.conf
</blockquote>
<p>------------</p>
<blockquote>
  Listen 80<br/>
  Listen 8079<br/>
 <br/>
&lt;ifmodule ssl_module=""&gt;<br/>
   Listen 443<br/>
&lt;/ifmodule&gt;<br/>
 <br/>
&lt;ifmodule mod_gnutls.c=""&gt;<br/>
   Listen 443<br/>
&lt;/ifmodule&gt; create link
</blockquote>
<p>------------</p>
<p>finally create a symbolic link so Apache services it</p>
<blockquote>
&gt;cd /etc/apache2/sites-enabled<br/>
&gt;ln -s ../sites-available/tracks.conf ./
</blockquote>
<p>restart Apache</p>
<blockquote>
&gt;systemctl restart apache2
</blockquote>
<p>------------</p>
<p>[[log-files-locations]]</p>
<p>Good to know for debugging: by default the Passenger log file is the global (not the per-vhost) Apache error log file. This is typically located in /var/log/apache2/error_log. You can find out the exact location of the Passenger error log by running</p>
<blockquote>
&gt;passenger-config --detect-apache2
</blockquote>
<h3>Run Tracks</h3>
<p>Congratulation! you are still alive and ready tu run Tracks for the first time!
<p>You need to create and admin account first.</p>
<p>Open the URL <a href="http://localhost:8079/signup">http://localhost:8079/signup</a> to start tracks for the first time</p>
<p>Later from the admin account you can create as many users as you want.</p>
<p>
    <img src="https://user-images.githubusercontent.com/59388944/114771899-6cf62980-9d6d-11eb-9dc3-cf08a9c5c37b.png" height="250"/>
</p>
<p>Note: this is NOT the same user as the MySQL user you defined for the database.</p>
<p>fill the fields with</p>
<p><code>user:</code>daniel</p>
<p><code>pass:</code>dAnIeL</p>
<p>
    <img src="https://user-images.githubusercontent.com/59388944/114771909-6f588380-9d6d-11eb-9ad4-3035d4f78f44.png" height="250"/>
</p>
<p>If you need to access Tracks from a mobile/cellular phone browser, visit <a href="http://yourdomain.com/mobile/">http://yourdomain.com/mobile/</a>.</p>
<p>This mobile version is a special, lightweight version of Tracks, designed to use on a mobile browser.</p>
<p>
  <br/>
</p>
<h4>Customise Tracks<h4/>
<p>Once logged in, add some Contexts and Projects, and then go ahead and add your actions. You might also want to visit the Preferences page to edit various settings to your liking.</p>
<p>------------</p>
<p>next time just connect using your internet browser to</p>
<p>
  <a href="http://localhost:8079/">http://localhost:8079/</a>
</p>
<p>or http://{ip of the machine with apache}:8079/</p>
<p>e.g. http://192.168.11.15:8079/
</p>

<p>
  if you used port 80 you can go directly <a href="http://localhost/">http://localhost/</a>
</p>
<p>------------</p>
<p>My calendar was in russian!!!</p>
<p>The problem is explained in this issue</p>
<p> <a href="https://github.com/TracksApp/tracks/issues/2553">https://github.com/TracksApp/tracks/issues/2553</a> </p>
<p>I posted there a workaround.</p>