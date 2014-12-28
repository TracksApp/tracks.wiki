Tracks
======

Tracks is a web-based application to help you implement David Allen’s Getting Things Done™ methodology. It was built using Ruby on Rails.

This is the easy way getting up and running with Tracks, which is one of the greatest software implementations of the GTD™ methodology.

This builds main parts are:

 - Ubuntu 14.04 
 - Tracks 2.2.3
 - Apache 2 (Passenger)
 - Sqlite3
 - Dockerize (Utility to simplify running applications in docker containers)

It utilizes mostly native Ubuntu 14.04 packages, thus rebuilding it will provide the latest updates.

For production use it is highly recommended to update the `site.yml.template` within the build repo, rename it to `site.yml` then rebuild the container.

Example on how to run a "stable" Tracks container (currently v2.2.3):

     docker run -d --name=tracks -p 80:80 staannoe/tracks:stable

Example on how to run a "development" Tracks container (currently v2.3RC1):

     docker run -d --name=tracks -p 80:80 staannoe/tracks:devel


 (This is the only command you need to issue to get Tracks running given you have Docker running on the machine)
<p>
References:
<p>
https://github.com/staannoe/tracks
<p>
https://registry.hub.docker.com/u/staannoe/tracks/
<p>
http://www.getontracks.org/