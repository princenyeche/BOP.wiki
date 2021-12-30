## Unable to sign in?
If you've encountered a problem within signing in while using the right password and username. There are two possibilities that could be the cause
* You do not have cookies enabled on your Browser. If you do not enable cookies, the app will be unable to work. We rely on setting a session for each user and thus cookies are required for the proper function of the app. The cookie expires the instant you close the tab of that browser window.

* You're not using all lower case letters for your username. The app requires that username be in lower cases. The moment you attempt to login with an upper case in your username, the app will not recognise your user even though the username is correct the way you registered it. A text on the sign in page shows an information that instructs you the user to key in username in small letters.

 
## Unable to receive verification email?
* When you register for an account, we send two emails, a welcome and a verification email. The latter, helps you verify your account, so we are certain that it's an actual user that has created an account within our system. If for some reason (i.e. organisation firewall prevents email delivery) It is advisable that you contact our [support](https://elfapp.website/support) to provide you with our domain name to whitelist.

* If you're using o365 as your mail provider, you might want to check if mimecast has blocked our domain based on your configuration. You can get your administrator to contact [mimecast](https://community.mimecast.com/s/contactsupport) to whitelist our domain after contacting our support as above and we've provided you with our domain.

* Alternatively, if for some reason you are unable to perform a whitelist of our domain, you can always re-register an account using an email address that is not blocking our domain. Mostly the user of a personal email address such as gmail.com to perform your bulk operation task.

## Received 500 error after login?
* At this time, this would be a rare case, the possibility is that you may have entered a wrong or non-existent Atlassian URL as your instance URL. You can navigate to the settings page after the said login and review the URL you've submitted during sign up.

## Received 400 error when deleting users?
* If the user account has been disabled from the organization level. This means that the user cannot be removed hence a 400 error.

## Unable to delete my account?
* If you're unable to delete your account and received a 500 (Internal server error), please wait for a few minutes (e.g. 10 minutes) and try again. Most probably, you've accumulated a lot of record and while deleting it, an error occurred of which a rollback was done. So attempting the same action afterward might alleviate the problem.