<p>This tips were prepared for [[Install Tracks 2.5 on Ubuntu 20.10]]</p>
<p>
  <br/>
</p>
</p><p>[[log-files-locations]]</p>
<p>
  <br/>
</p>
<p>the directory /var/www is where Apache2 expects to have the websites (in Ubuntu, Debian flavors)</p>
<p>
  <br/>
</p>
<p>For debugging the Apache error log files are typically located in /var/log/apache2/</p>
<p>
  <br/>
</p>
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
  <p>&gt;systemctl start apache2.service</p>
  <p>&gt;systemctl stop apache2.service</p>
</blockquote>
<p>
  <br/>
</p>
<p>If you have a name inside /etc/hostname you can also use that name instead of localhost.</p>
<p>
  <br/>
</p>
<h4>some errors I encountered</h4>
<p>when checking the stauts I get</p>
<blockquote>
AH00558: apache2: Could not reliably determine the server's fully qualified domain name
</blockquote>
<p>If you get this kind of error go to /etc/apache2/apache2.conf and insert the following line to the file</p>
<blockquote>
ServerName localhost
</blockquote>
<p>after the changes you need to reload apache</p>
<blockquote>
&gt;systemctl reload apache2
</blockquote>
<p>the previous error should disappear</p>


