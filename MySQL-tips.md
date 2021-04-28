<p>This tips were prepared for [[Install Tracks 2.5 on Ubuntu 20.10]]</p>
<p>
  <br/>
</p><p>[[log-files-locations]]</p>
<p>
  <br/>
</p>
<h3 class="title">MySQL 8.0 Reference Manual</h3>
    <p>
      <a href="https://dev.mysql.com/doc/refman/8.0/en/">https://dev.mysql.com/doc/refman/8.0/en/</a>
    </p>
    <p>
      <br/>
    </p>
<p>for Ubuntu or Debian distributions</p>
    <p>
      <br/>
    </p>
<p>To enable or disable the automatic start of MySQL service when you boot your machine use</p>tmp/partkeepr
    <blockquote>
      <p>&gt;systemctl enable mysql</p>
      <p>&gt;systemctl disable mysql</p>
    </blockquote>
    <p>
      <br/>
    </p>
    <p>To start or stop manually the MySQL service use</p>
    <blockquote>
      <p>&gt;systemctl start mysql.service</p>
      <p>&gt;systemctl stop mysql.service</p>
    </blockquote>
    <p>
      <br/>
    </p>
    <p>To show the status use</p>
    <blockquote>
      <p>&gt;systemctl status mysql.service</p>
    </blockquote>
    <p>also check the errors with</p>
    <blockquote>
      <p>&gt;journalctl -xe</p>
    </blockquote>
   <p>
      <br/>
    </p>
<h3>Launch the MySQL console</h3>
<p>from the Linux terminal console type</p>
<blockquote>
&gt;mysql -u root -p<br/>
</blockquote>
<p>or for a specific user</p>
<blockquote>
&gt;mysql -u <em> <strong>user_name</strong> </em> -p<br/>
</blockquote>
   <p>
      <br/>
    </p>
<h3>MySQL - change the default of default_authentication_plugin</h3>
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
    <p>(info <a href="http://dev.mysql.com/doc/mysql/en/server-system-variables.html">href="http://dev.mysql.com/doc/mysql/en/server-system-variables.html</a> 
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
    <p>
      <br/>
    </p>
<h3>Import Export the content of the database</h3>
    <blockquote>
      <p>&gt;mysqldump -u  <strong>user_name</strong> -p <strong>db_name</strong> &gt; /path/exported_data.sql</p>
    </blockquote>
    <p>set  <strong>user_name</strong> and <strong>db_name</strong> accordingly.</p>
    <p>e.g.</p>
    <blockquote>
      <p>&gt;mysqldump -u daniel -p tempe &gt; ~/tracks.sql</p>
    </blockquote>
    <p>The command will ask for the password of the SQL user.</p>
    <p>If you get the error <code>mysqldump: Error: 'Access denied;</code></p>
<p>you need (at least one of) the PROCESS privilege(s) for this operation' when trying to dump tablespaces</p>
    <p>if your user root doesn't have a  password ... you can use root (note that the line is without -p)</p>
    <blockquote>
      <p>&gt;mysqldump -u root tempe &gt; ~/tracks.sql</p>
    </blockquote>
    <p>
      <br/>
    </p>
<h3>Import the SQL file</h3>
    <p>Sometimes it is required to drop all the table before the import, you need to check for your case.</p>
    <p>at the command line do</p>
    <blockquote>
      <p>&gt;mysql -u <strong>user_name</strong> -p <strong>db_name</strong> &lt; /path/exported_data.sql</p>
    </blockquote>
    <p>e.g.</p>
    <blockquote>
      <p>&gt;mysql -u daniel -p tempe &lt; ~/tracks.sql</p>
    </blockquote>
   <p>
      <br/>
    </p>
<h3>Assign privileges for a user on a database</h3>
<p> <a href="https://dev.mysql.com/doc/refman/8.0/en/grant.html#grant-privileges">refman/8.0/ grant-privileges</a></p>
<p>These are examples on how to grant some privileges</p>
    <blockquote>
mysql&gt; GRANT USAGE ON *.* TO <em> <strong>user_name</strong> </em>@localhost;<br/>
mysql&gt; GRANT ALL PRIVILEGES ON <em> <strong>thisdb</strong> </em>.* TO <em> <strong>user_name</strong> </em>@localhost;<br/>
mysql&gt; GRANT GRANT OPTION ON <em> <strong>thisdb</strong> </em>.* TO <em> <strong>user_name</strong> </em>@localhost;  # Enables you to grant to or revoke from other users those privileges that you yourself possess.<br/>
mysql&gt;GRANT PROCESS ON *.* TO <em> <strong>user_name</strong> </em>@localhost;<br/>
mysql&gt;quit;
</blockquote>
    <p>
      <br/>
    </p>
    <p>Show privileges granted to the current MySQL user</p>
    <blockquote>mysql&gt; SHOW GRANTS;</blockquote>
    <p>Show privileges granted to the MySQL user (if you don’t specify a host for the user name, MySQL assumes % as the host):</p>
    <blockquote>mysql&gt; SHOW GRANTS FOR '<strong>user_name</strong>';</blockquote>
    <p>Show privileges granted to a particular MySQL user account from a given host:</p>
    <blockquote>mysql&gt; SHOW GRANTS FOR '<strong>user_name</strong>'@'<strong>host</strong>';</blockquote>
