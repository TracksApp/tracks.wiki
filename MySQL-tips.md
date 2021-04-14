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