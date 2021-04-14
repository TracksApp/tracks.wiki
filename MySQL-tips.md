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