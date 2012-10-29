If you use Google Calendar or another calendar service that supports subscribing to remote calendars, you can set it up so that your todos with due dates show up on your calendar.

Here are some general instructions to set it up:
1. First, Google's calendar uses their googlebot crawler to fetch your calendar data. The default robots.txt file that comes with tracks tells all robots they are blocked. So, even though you have told it to come here, the robot respects the rules and will not fetch you calendar without a change to the robots.txt file in your tracks installation.
`------------------------------ public/robots.txt ------------------------------
index 8e1d420..175381b 100644
@@ -1,5 +1,9 @@
 # See http://www.robotstxt.org/wc/norobots.html for documentation on how to use the robots.txt file
 #
 # To ban all spiders from the entire site uncomment the next two lines:
+User-Agent: Googlebot
+Allow: /calendar.ics?
+Disallow: /
+
 User-Agent: *
 Disallow: /
`

2. Visit your tracks calendar page by using the menu View >> Calendar or type in the URL directly (for example: http://your.tracks.domain/calendar). 
3. On this page, you will find a listing of your todos grouped chronologically. On the right side of the page, you will find a iCal icon that links to your calendar feed. Copy this link (if you have a two button mouse, usually you will find a "copy link" option on a right click. Other systems may vary.)
4. Now, go to your google calendar page. On the left sidebar, you will find a section for "other calendars". Click the down arrow to show the menu and then click "Add by URL". In the popup window, paste in the link you copied earlier and click the "add calendar" button. 
