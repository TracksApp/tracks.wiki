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