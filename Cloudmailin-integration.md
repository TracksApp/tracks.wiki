# Features
* Creating tasks directly from emails

# Requirements
* Cloudmailin account, either create one at http://cloudmailin.com/ or get it through your hoster, e.g. Heroku

# Installation
1. Setting the Cloudmailin secret key in your site.yml, see also http://docs.cloudmailin.com/receiving_email/securing_your_email_url_target/
2. Configure your Cloudmailin address to post to http://www.yourhost.tld/integrations/cloudmailin URL
3. Configure your default email context inside Tracks

# Usage
1. Send an email to you Cloudmailin address and see its subject used as a new tasks text and its body as the description