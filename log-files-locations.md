<h2>Tracks logs</h2>
    <p>normally at</p>
    <p>
      <strong>
        <em>tracks_web_server_directory</em>
      </strong>/log/production.log</p>
    <p>
      <br/>
    </p>
<h2>Apache web server logs</h2>
    <p>the place is defined during the configuration of Apache to host Tracks</p>
<p>normally something like</p>
    <p>(Ubuntu, Debian)</p>
    <p>ErrorLog "/var/log/apache2/tracks_error.log"</p>
    <p>CustomLog "/var/log/apache2/tracks_access.log"</p>
    <p>or</p>
    <p>(CentOS, RedHat)</p>
    <p>ErrorLog "/var/log/httpd/tracks_error.log"</p>
    <p>CustomLog "/var/log/httpd/tracks_access.log"</p>
    <p>
      <br/>
    </p>
<h2>MySQL database server logs</h2>
    <p>error log, slow query log and general query log : text format.</p>
    <p>The binary, relay, and DDL logs are all binary in format, and they are designed for use primarily by MySQL itself, specifically for tasks such as server replication and data recovery</p>
    <p>log settings are managed via a user-editable configuration file such as /etc/mysql/mysql.conf.d/mysqld.cnf</p>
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
    <p>typically</p>
    <p>error.log or mysqld.log in /var/log/ or var/log/mysql/</p>
    <p>data directory typically /var/lib/mysql/ will serve as the default destination for any logs that are enabled without an alternate path</p>
    <p>
      <br/>
    </p>
<h2>Passenger</h2>
<p>by default the Passenger log file is the global (not the per-vhost) Apache error log file. This is typically located in /var/log/apache2/error_log. You can find out the exact location of the Passenger error log by running</p>
<blockquote>
&gt;passenger-config --detect-apache2
</blockquote>
