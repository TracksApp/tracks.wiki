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
<h2>MySQL database servr logs</h2>
    <p>
      <br/>
    </p>
<h2>Passenger</h2>
<p>by default the Passenger log file is the global (not the per-vhost) Apache error log file. This is typically located in /var/log/apache2/error_log. You can find out the exact location of the Passenger error log by running</p>
<blockquote>
&gt;passenger-config --detect-apache2
</blockquote>
