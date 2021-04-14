<p>------------</p>
    <p>
      <a href="https://www.getontracks.org/">https://www.getontracks.org/</a>
    </p>
    <p>
      <a href="https://github.com/TracksApp/tracks/releases">https://github.com/TracksApp/tracks/releases</a>
    </p>
    <p>
      <a href="https://groups.google.com/g/tracksapp">https://groups.google.com/g/tracksapp</a>
    </p>
    <p>
      <br/>
    </p>
    <p>It helps to keep track of many projects and the actions needed for each of them.</p>
    <p>You can create contexts such as ''home'', ''tired'', ''work'', ''library'' or whatever so you know what actions you should do when you are on which context.</p>
    <p>You can also have recurrent actions and if you think you can only do something tomorrow or next week, there's 2 handy buttons (+1 and +7) to have the action go away and come back later. There's also a mobile phone login page which should load faster.</p>
    <p>
      <br/>
    </p>
    <p>Tracks will be served by Phusion Passenger through Apache in a subdir of its own.</p>
    <p>MySQL will be used for the database.</p>
<p>------------</p>
    <p>it is not the best practice... but normally I do</p>
    <blockquote>
      <p>&gt;sudo -i</p>
    </blockquote>
    <p>at the beginning to avoid all the sudos during the installation</p>
<p>------------</p>
    <h3>Install LAMP</h3>
    <p>
      <br/>
    </p>
    <p>LAMP = Linux, Apache, MySQL, PHP</p>
    <p>We'll just install Apache and MySQL</p>
    <h4>Install Apache and MySQL</h4>
    <blockquote>&gt;apt install apache2<br/> &gt;apt install mysql-server<br/> &gt;apt install mysql-client</blockquote>
    <blockquote>&gt;systemctl enable mysql</blockquote>
    <blockquote>&gt;systemctl  start mysql.service</blockquote>
<p>------------</p>
    <p>To enable or disable the automatic start of MySQL service when you boot your machine use</p>
    <blockquote>
      <p>&gt;systemctl enable mysql</p>
      <p>&gt;systemctl disable mysql</p>
    </blockquote>
    <p>
      <br/>
    </p>
    <p>To start or stop manually the MySQL service use</p>
    <blockquote>
      <p>&gt;systemctl  start mysql.service</p>
      <p>&gt;systemctl stop mysql.service</p>
    </blockquote>
<p>------------</p>
    <h3>Install Ruby</h3>
    <br/>
    <p>Tracks requires Ruby 2.5 or greater. Most of the testing is done with 2.6.</p>
    <blockquote>
      <p>&gt;apt install unzip</p>
      <p>&gt;apt install zlib1g-dev</p>
      <p>&gt;apt install ruby</p>
      <p>&gt;apt install rubygems</p>
      <p>#  forces</p>
      <p>#  &gt;apt install ruby2.7</p>
      <p>#  &gt;apt install fonts-lato</p>
      <p>#  &gt;apt install libruby2.7</p>
      <p>#  &gt;apt install rake</p>
      <p>#  &gt;apt install ruby-minitest</p>
      <p>#  &gt;apt install ruby-net-telnet</p>
      <p>#  &gt;apt install ruby-power-assert</p>
      <p>#  &gt;apt install ruby-test-unit</p>
      <p>#  &gt;apt install ruby-xmlrpc</p>
      <p>#  &gt;apt install rubygems-integration</p>
      <p>#  and suggests</p>
      <p>#  &gt;apt install ri</p>
      <p>#  &gt;apt install ruby-dev</p>
      <p>&gt;apt install bundler</p>
      <p>#  forces</p>
      <p>#  &gt;apt install libgmp-dev</p>
      <p>#  &gt;apt install libgmpxx4ldbl</p>
      <p>#  &gt;apt install ruby-bundler</p>
      <p>#  &gt;apt install ruby-connection-pool</p>
      <p>#  &gt;apt install ruby-dev</p>
      <p>#  &gt;apt install ruby-molinillo</p>
      <p>#  &gt;apt install ruby-net-http-persistent</p>
      <p>#  &gt;apt install ruby-thor</p>
      <p>#  &gt;apt install ruby2.7-dev</p>
      <p>#  &gt;apt install ruby2.7-doc</p>
      <p>#  and suggests</p>
      <p>#  &gt;apt install gmp-doc</p>
      <p>#  &gt;apt install libgmp10-doc</p>
      <p>#  &gt;apt install libmpfr-dev</p>
      <p>
        <br/>
      </p>
      <p>&gt;apt install thin</p>
      <p>#  forces</p>
      <p>#  &gt;apt install ruby-daemons</p>
      <p>#  &gt;apt install ruby-eventmachine</p>
      <p>
        <br/>
      </p>
      <p>&gt;apt install build-essential</p>
      <p>&gt;apt install libapache2-mod-passenger</p>
      <p>#  forces</p>
      <p>#  &gt;apt install passengerrake time:zones:local</p>
      <p>#  &gt;apt install ruby-rack</p>
      <p>#  and suggests</p>
      <p>#  &gt;apt install nodejs</p>
      <p>#  &gt;apt install passenger-doc</p>
      <p>#  &gt;apt install rails</p>
      <p>
        <br/>
      </p>
      <p>&gt;<s>apt install libopenssl-ruby</s>
      </p>
      <p>&gt;apt install libssl-dev</p>
      <p>&gt;apt install libpq-dev</p>
      <p>&gt;apt install libxml2-dev</p>
      <p>&gt;apt install libxslt-dev</p>
      <p>&gt;apt install libsqlite3-dev</p>
      <p>
        <br/>
      </p>
      <p># if you use MySQL database</p>
      <p>&gt;<s>apt install libmysqld-dev</s>
      </p>
      <p>&gt;<s>apt install libdbd-mysql-ruby</s>
      </p>
      <p>&gt;apt install libmysqlclient-dev</p>
      <p>
        <br/>
      </p>
      <p>#if you use Maria database</p>
      <p>&gt;apt install libmariadbd-dev # for de server, d:demon</p>
      <p>&gt;apt install libmariadb-dev # for the client</p>
    </blockquote>
<p>------------</p>
    <p>As explained here</p>
    <p>
      <a href="https://bugs.launchpad.net/ubuntu/+source/ruby-thor/+bug/1885424">https://bugs.launchpad.net/ubuntu/+source/ruby-thor/+bug/1885424</a>
    </p>
    <p>
      <br/>
    </p>
    <p>the following change on the files has broken their magic...</p>
    <p>-----------------------------------------------------------------------------</p>
    <p>/usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendored_molinillo.rb</p>
    <p>
      <br/>
    </p>
    <p>--- a/lib/bundler/vendored_molinillo.rb</p>
    <p>+++ b/lib/bundler/vendored_molinillo.rb</p>
    <p>@@ -1,4 +1,4 @@</p>
    <p> # frozen_string_literal: true</p>
    <p>
      <br/>
    </p>
    <p> module Bundler; end</p>
    <p>-require_relative "vendor/molinillo/lib/molinillo"</p>
    <p>+require "molinillo"</p>
    <p>
      <br/>
    </p>
    <p>-----------------------------------------------------------------------------</p>
    <p>/usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendored_thor.rb</p>
    <p>
      <br/>
    </p>
    <p>
      <br/>
    </p>
    <p>--- a/lib/bundler/vendored_thor.rb</p>
    <p>+++ b/lib/bundler/vendored_thor.rb</p>
    <p>@@ -2,7 +2,7 @@</p>
    <p>
      <br/>
    </p>
    <p> module Bundler</p>
    <p>   def self.require_thor_actions</p>
    <p>- require_relative "vendor/thor/lib/thor/actions"</p>
    <p>+ require "thor/actions"</p>
    <p>   end</p>
    <p> end</p>
    <p>-require_relative "vendor/thor/lib/thor"</p>
    <p>+require "thor"</p>
    <p>-----------------------------------------------------------------------------</p>
    <p>you can revert the changes or the files from the master branch of github <span class="nolink"> <span class="nolink"> <span class="nolink"> <a href="https://github.com/rubygems/rubygems">https://github.com/rubygems/rubygems</a> </span> </span> </span>
    </p>
    <p>
      <span class="nolink"> </span>also you need to copy from the master branch the directories</p>
    <p>vendor/thor and vendor/molinillo</p>
    <p>
      <span class="nolink">into the <span class="nolink">directory</span> /usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendor <br/> </span>
    </p>
<p>------------</p>
    <h3>Install Tracks</h3>
    <p>you can download a selected releases from <a href="https://github.com/TracksApp/tracks/releases/tag/v2.5.1">https://github.com/TracksApp/tracks/releases/tag/v2.5.1</a>
    </p>
    <p>
      <br/>
    </p>
    <p>/var/www is where Apache2 expects to have the websites (in Ubuntu, Debian flavors)</p>
    <blockquote>
      <p>&gt;cd /var/www</p>
      <p>&gt;git clone <span class="nolink"> <span class="nolink">https://github.com/TracksApp/tracks.git</span> </span>
      </p>
    </blockquote>
    <p>this will create the directory <strong>tracks</strong> and download the files from github</p>
<p>------------</p>
    <h3>Configure the parameter files</h3>
    <p>
      <br/>
    </p>
    <p>create the configuration file database.yml from the file database.yml.tmpl</p>
    <p>create the configuration file site.yml from the file site.yml.tmpl</p>
    <p>
      <br/>
    </p>
    <p>from inside the <strong>tracks</strong> directory</p>
    <blockquote>
      <p>&gt;cp ./config/database.yml.tmpl ./config/database.yml</p>
      <p>&gt;cp ./config/site.yml.tmpl ./config/site.yml</p>
    </blockquote>
    <p>
      <br/>
    </p>
<p>------------</p>
database.yml
<p>------------</p>

        <p>you can use the nano text editor</p>
        <blockquote>
          <p>&gt;nano database.yml</p>
        </blockquote>
        <p>Normally you edit only the "production" section</p>
        <p>the words in red are the names you need to choose for the database, the user and password. This must match what you later use when manually creates the database.</p>
        <blockquote>
          <p>production:</p>
          <p>  adapter: mysql2</p>
          <p>  database: <span style="color: rgb(255,0,0);">tempe</span>
          </p>
          <p>  encoding : utf8</p>
          <p>  host: localhost</p>
          <p>  username: <span style="color: rgb(255,0,0);">daniel</span>
          </p>
          <p>  password: <span style="color: rgb(255,0,0);">DANIEL</span>
          </p>
        </blockquote>
        <p>if you use sqlite</p>
        <blockquote>
          <p>production:</p>
          <p>  adapter: sqlite3</p>
          <p>  database: db/tracks-20-blank.sqlite3.db</p>
          <p>  pool: 5</p>
          <p>  timeout: 5000</p>
        </blockquote>
<p>------------</p>
      <p>site.yml</p>
<p>------------</p>
        <p>you can use the nano text editor</p>
        <blockquote>
          <p>&gt;nano site.yml</p>
        </blockquote>
        <p>Choose a new secret token and set the correct time zone</p>
        <blockquote>
          <p>secret_token: ''<span style="color: rgb(255,0,0);">change-me</span>''</p>
          <p>time_zone: ''<span style="color: rgb(255,0,0);">UTC</span>''</p>
          <p>admin_email : <span style="color: rgb(255,0,0);">my.email@domain.com</span>
          </p>
        </blockquote>
        <p>
          <br/>
        </p>
        <p>For the time zone setting you can use the command</p>
        <blockquote>
          <p>
            <s>&gt;rake --rakefile=/var/www/tracks/Rakefile time:zones:local</s>
          </p>
          <p>&gt;bundle <span class="pl-c1">exec</span> rake time:zones:local</p>
        </blockquote>
        <p>to see all available timezones on your machine</p>
        <p>
          <br/>
        </p>
        <p>If you intend to use Tracks behind a web server or reverse proxy with https enabled, ensure to set force_ssl option to true.</p>
<p>------------</p>
    <p>If you are using Windows, you may need to check the ‘shebang’ lines (#!/usr/bin/env ruby) of the /public/dispatch.* files and all the files in the /script directory.</p>
    <p>They are set to #!/usr/bin/env ruby by default.</p>
    <p>This should work for all Unix based setups (Linux or Mac OS X), but Windows users will probably have to change it to something like #c:/ruby/bin/ruby to point to the Ruby binary on your system.</p>
<p>------------</p>
    <h3>Adjust owner and owner group for the downloaded files</h3>
    <p>set the owner and the owner group of all the files to www-data</p>
    <blockquote>
      <p>&gt;chown -R www-data:www-data <strong>tracks</strong>
      </p>
    </blockquote>
    <p>then you need to set the access rights, the simplest way is at  /var/www execute</p>
    <blockquote>
      <p>&gt;chmod -R 777 tracks</p>
    </blockquote>
    <p>later once you have all running you can correctly set</p>
    <blockquote>
      <p>
        <br/>&gt; find /var/www/tracks -type d -exec chmod 700 '{}' \;</p>
      <p>&gt; find /var/www/tracks -type f -exec chmod 600 '{}' \;</p>
      <p>&gt; find /var/www/tracks/script -type f -exec chmod 700 '{}' \;</p>
    </blockquote>
    <p>The ''find'' and ''chmod'' commands will set permissions as ''700'' for all directories and files inside the ''script'' directory.</p>
    <p>All other files will have permissions set to ''600''.</p>
    <p>All the files will be owned by the user ''www-data'' which is the user that runs Apache</p>
<p>------------</p>
    <h3>MySQL - change the default of default_authentication_plugin</h3>
    <p>
      <br/>
    </p>
    <p>since Mysql version 8.0 the default values has been changed from mysql_native_password to caching_sha2_password</p>
    <p>this needs to be reverted in the cnf file</p>
    <p>
      <br/>
    </p>
    <p>for my installation /etc/mysql/my.cnf is a symbolic link to /etc/alternatives/my.cnf which is a symbolic link to /etc/mysql/mysql.cnf</p>
    <p>so we need to edit the file /etc/mysql/mysql.cnf</p>
    <p>add the following at the end of the file</p>
    <blockquote>
      <p>[mysqld]</p>
      <p>default_authentication_plugin=mysql_native_password</p>
    </blockquote>
    <p>the group [mysqld] is for the server, for the client the group is [mysql]</p>
    <p>(info <span class="nolink">http://dev.mysql.com/doc/mysql/en/server-system-variables.html</span>
    </p>
    <p>
      <a href="https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html">https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html</a> )</p>
    <p>
      <br/>
    </p>
    <p>possible places of the cnf file</p>
    <ul>
      <li>/etc/my.cnf</li>
      <li>/etc/mysql/my.cnf</li>
      <li>$MYSQL_HOME/my.cnf</li>
      <li>[datadir]/my.cnf</li>
      <li>~/.my.cnf</li>
    </ul>
<p>------------</p>
    <h3>Manually create the database</h3>
    <p>Tracks is tested on MySQL and SQLite, but PostgreSQL can also be used.</p>
    <p>Of the three, SQLite requires the least configuration but is also the least performant and may make it difficult to operate in the future.</p>
    <p>We recommend either MySQL or PostgreSQL.</p>
    <p>Whatever your choice, the appropriate database software must be installed.</p>
    <p>
      <br/>
    </p>
    <p>Create MySQL database and grant access to user</p>
    <p>You need to create a database and database-user to use with Tracks, in this guide the name of the database is <strong>tempe</strong>, we create a user <strong>daniel</strong> with a password <strong>DANIEL</strong> with all priviliges to access the database<em> </em>
    </p>
    <blockquote>
      <p>&gt;mysql -u root -p</p>
      <p>mysql&gt; CREATE DATABASE <em> <strong>tempe</strong> </em> CHARACTER SET UTF8;</p>
      <p>mysql&gt; CREATE USER <strong>daniel</strong>@localhost IDENTIFIED WITH mysql_native_password BY '<strong>DANIEL</strong>';</p>
      <p>mysql&gt; GRANT USAGE ON *.* TO daniel@localhost;</p>
      <p>mysql&gt; GRANT ALL PRIVILEGES ON <em> <strong>tempe</strong> </em>.* TO daniel@localhost;</p>
      <p>mysql&gt; GRANT GRANT OPTION ON <em> <strong>tempe</strong> </em>.* TO daniel@localhost;  # Enables you to grant to or revoke from other users those privileges that you yourself possess.</p>
      <p>mysql&gt;quit;</p>
    </blockquote>
    <p>Note: for the dump of the database you need to add the <strong>global</strong> PROCESS privilege to the user running the command</p>
    <blockquote>
      <p>mysql&gt;GRANT PROCESS ON *.* TO daniel@localhost;</p>
    </blockquote>
    <p>you can use the following to verify that the database and the user were created</p>
    <blockquote>
      <p>mysql&gt; SHOW DATABASES;</p>
      <p>mysql&gt; SELECT User FROM mysql.user;</p>
      <p>mysql&gt; quit</p>
    </blockquote>
    <p>if needed you can restart the MySQL service</p>
    <blockquote>
      <p>&gt;service mysql restart</p>
    </blockquote>
    <p>you can use the following that MySQL is running ok</p>
    <blockquote>
      <p>&gt;service mysql status</p>
    </blockquote>
    <p>to explicitly change an already existent user to use mysql_native_password you can use these commands</p>
    <blockquote>
      <p>mysql&gt; ALTER USER 'daniel'@'localhost' IDENTIFIED WITH mysql_native_password BY 'daniel';</p>
      <p>mysql&gt; FLUSH PRIVILEGES;</p>
    </blockquote>
<p>------------</p>
    <h3>Install the required Ruby libraries known as ‘gems’</h3>
    <p>The Bundler tool makes it easy to install all the gems that Tracks needs, and ensures that they are all the correct versions.</p>
    <p>go to the directory where you installed Tracks and run</p>
    <blockquote>
      <p>&gt;cd /var/www/tracks</p>
      <p>&gt;bundle config set without 'development test sqlite'</p>
      <p>&gt;bundle install</p>
    </blockquote>
    <p>This can take some time depending on the speed of your internet connection and the speed of the system you are installing Tracks on.</p>
    <p>
      <br/>
    </p>
    <p>later in time you can update with</p>
    <blockquote>
      <p>&gt;bundle update</p>
    </blockquote>
<p>------------</p>
    <h3>Populate database</h3>
    <p>This will set up your database with the required structure to hold Tracks’ data.</p>
    <p>go to the directory where you installed Tracks and run</p>
    <blockquote>
      <p>&gt;cd /var/www/tracks</p>
      <p>
        <s>&gt;rake --rakefile=/var/www/tracks/Rakefile db:migrate RAILS_ENV=production</s>
      </p>
      <p>&gt;bundle <span class="pl-c1">exec</span> rake db:migrate RAILS_ENV=production</p>
    </blockquote>
<p>------------</p>
    <h3>Precompile assets</h3>
    <p>Static assets (images, stylesheets, and javascript) need to be compiled in order for them to work correctly with the new asset pipeline feature in Rails.</p>
    <p>go to the directory where you installed Tracks and run</p>
    <blockquote>
      <p>&gt;cd /var/www/tracks</p>
      <p>
        <s>&gt;rake --rakefile=/var/www/tracks/Rakefile assets:precompile RAILS_ENV=production</s>
      </p>
      <p>&gt;bundle <span class="pl-c1">exec</span> rake assets:precompile RAILS_ENV=production</p>
    </blockquote>
<p>------------</p>
    <p>ToDo:  test this</p>
    <p>
      <br/>
    </p>
    <p>Optional; if you don't have SSL certificate<br/> <br/>    generate certificates, e.g. in /home/ubuntu/certificates<br/> <br/>&gt;openssl req -newkey rsa:2048 -nodes -keyout key.pem -out req.pem<br/>&gt;openssl x509 -req -days 365 -in req.pem -signkey key.pem -out cert.pem<br/> <br/>Run tracks with thin + ssl</p>
    <p>(in tracks-2.3.0 folder)<br/> <br/>&gt;bundle exec thin start -e production --ssl --ssl-verify --ssl-key-file /home/ubuntu/certificates/key.pem --ssl-cert-file /home/ubuntu/certificates/cert.pem</p>
<p>------------</p>
    <h3>Run Apache</h3>
    <h4>Enable module rewrite</h4>
    <blockquote>&gt;a2enmod rewrite</blockquote>
    <h4>Activate the new configuration</h4>
    <blockquote>&gt;systemctl restart apache2</blockquote>
    <p>you can check the status, to see that up to here everything is ok, with</p>
    <blockquote>
      <p>&gt;systemctl status apache2.service</p>
      <p>&gt;journalctl -xe</p>
    </blockquote>
    <p>if apache was installed correctly and is running go with your browser to <span class="nolink">http://localhost</span> you should see the Apache webserver page</p>
<p>------------</p>
    <p>To enable or disable the automatic start of Apache2 service when you boot your machine use</p>
    <blockquote>
      <p>&gt;systemctl enable apache2.service</p>
      <p>&gt;systemctl disable apache2.service</p>
    </blockquote>
    <p>
      <br/>
    </p>
    <p>To start or stop manually the Apache2 service use</p>
    <blockquote>
      <p>&gt;systemctl  start apache2.service</p>
      <p>&gt;systemctl stop apache2.service</p>
    </blockquote>
<p>------------</p>
    <h3>Setup Apache to run your website</h3>
    <p>at /etc/apache2/sites-available/ create the file tracks.conf</p>
    <p>you can make a copy from 000-default.conf</p>
    <p>
      <br/>
    </p>
    <p>IMPORTANT</p>
    <p>The default/standard port for http is 80.</p>
    <p>As I already have a web site already running I select the port 8079</p>
    <p>(the port 8080 is another usual choice, that in my case is also already in use for VNC)</p>
    <p>NOTE: if you go for the standard port 80, you need to remove the symbolic link "000-default.conf" in /etc/apache2/sites-enabled to have only your Tracks web "enabled" and running for Port 80 (also you need to use 80 where I refer to 8079)</p>
    <p>
      <br/>
    </p>
    <p>(the use of libapache2-mod-passenger makes Passenger in Apache to auto-detect the rails app)</p>
    <p>
      <br/>
    </p>
    <p>edit your website configuration file</p>
    <blockquote>&gt;nano /etc/apache2/sites-available/tracks.conf</blockquote>
<p>------------</p>
      &lt;VirtualHost *:8079&gt;<br/>    ServerName tracks.local<br/> <br/>    DocumentRoot /var/www/tracks/public<br/>    AcceptPathInfo on<br/> <br/>    ErrorDocument 403 "&lt;h1&gt;Site update in progress. Check back in a few minutes.&lt;/h1&gt;"<br/> <br/>    &lt;Directory /var/www/tracks/public&gt;<br/>       Require all granted<br/>       AllowOverride All<br/>    &lt;/Directory&gt;<br/> <br/>    ## Logging<br/>    ErrorLog "/var/log/apache2/tracks_error.log"<br/>    ServerSignature Off<br/>    CustomLog "/var/log/apache2/tracks_access.log" combined<br/>&lt;/VirtualHost&gt;
<p>------------</p>
    <p>now edit the file /etc/apache2/ports.conf and add the Listen for port 8079</p>
    <blockquote>&gt;nano /etc/apache2/ports.conf</blockquote>
<p>------------</p>
        <p>Listen 80<br/>Listen 8079<br/> <br/>&lt;ifmodule ssl_module=""&gt;<br/>   Listen 443<br/>&lt;/ifmodule&gt;<br/> <br/>&lt;ifmodule mod_gnutls.c=""&gt;<br/>   Listen 443<br/>&lt;/ifmodule&gt; create link</p>
<p>------------</p>
    <p>finally create a symbolic link so Apache services it</p>
    <blockquote>&gt;cd /etc/apache2/sites-enabled<br/>&gt;ln -s ../sites-available/tracks.conf ./</blockquote>
    <p>restart Apache</p>
    <blockquote>&gt;systemctl restart apache2</blockquote>
<p>------------</p>
    <p> By default, the Passenger log file is the global (not the per-vhost) Apache error log file.</p>
    <p>This is typically located in /var/log/apache2/error_log.</p>
    <p>
      <br/>
    </p>
    <p>You can find out the exact location of the error log by running</p>
    <p>&gt;passenger-config --detect-apache2.</p>
<p>------------</p>
    <p>You'll need to create and admin account first.</p>
    <p>Open the URL <a href="http://localhost/tracks">http://localhost:8079/signup</a> to start tracks for the first time</p>
    <p>From the admin account you can create as many users as you want.</p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="tracks_01.png"/>
      </ac:image>
    </p>
    <p>user:daniel</p>
    <p>pass:daniel</p>
    <p>
      <ac:image ac:height="250" ac:thumbnail="true">
        <ri:attachment ri:filename="tracks_02.png"/>
      </ac:image>
    </p>
    <p>
      <a href="http://localhost/tracks">http://localhost:8079/tracks</a>
    </p>
    <p>If you need to access Tracks from a mobile/cellular phone browser, visit <a href="http://yourdomain.com/mobile/">http://yourdomain.com/mobile/</a>.</p>
    <p>This mobile version is a special, lightweight version of Tracks, designed to use on a mobile browser.</p>
    <p>
      <br/>
    </p>
    <p>Customise Tracks<br/> <br/>Once logged in, add some Contexts and Projects, and then go ahead and add your actions. You might also want to visit the Preferences page to edit various settings to your liking.</p>
<p>------------</p>
    <p>next time just connect using your internet browser to</p>
    <p>
      <span class="nolink">http://localhost:8079/</span>
    </p>
    <p>
      <br/>
    </p>
    <p>http://{ip of the machine with apache}:8079/</p>
    <p>e.g. <span class="nolink">http://192.168.11.15:8079/</span>
    </p>
    <p>
      <span class="nolink"> <br/> </span>
    </p>
    <p>
      <span class="nolink">if you used port 80 you can directly do</span>
    </p>
    <p>
      <span class="nolink"> <span class="nolink">http://localhost/</span> <br/> </span>
    </p>
    <p>
      <span class="nolink">http://{ip of the machine with apache}/</span>
    </p>
    <p>
      <span class="nolink">e.g. <span class="nolink">http://192.168.11.15/</span> <br/> </span>
    </p>
<p>------------</p>