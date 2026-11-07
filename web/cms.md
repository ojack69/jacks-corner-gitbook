# CMS

## Liferay

Administrative default pages:

```
?p_p_id=com_liferay_login_web_portlet_LoginPortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_com_liferay_login_web_portlet_LoginPortlet_mvcRenderCommandName=%2Flogin%2Flogin&saveLastPath=false

?p_p_id=com_liferay_login_web_portlet_LoginPortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_com_liferay_login_web_portlet_LoginPortlet_mvcRenderCommandName=%2Flogin%2Fcreate_account&saveLastPath=false

?p_p_id=com_liferay_login_web_portlet_LoginPortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_com_liferay_login_web_portlet_LoginPortlet_mvcRenderCommandName=%2Flogin%2Fforgot_password&saveLastPath=false

/c/portal/control_panel

/portal/invoker

/api/jsonws
```

## Wordpress

Version Enumeration:

- Check WordPress Meta Generator Tag.
- Check the WordPress readme .html/license. txt file
- Inspect HTTP response headers for version information (X-Powered-By).
- Check the login page for the WordPress version as it is usually displayed.
- Check the WordPress REST APl (/wp-json/) and look for the version field in the JSON response.
- Analyze JS and CSS files for version information.
- Examine the WordPress changelog files with information on version updates.
- Look for files like changelog.txt o readme.txt in the WordPress directory.

Users Enumeration:

- Username ID brute force - You can enumerate valid users from a WordPress site by Brute Forcing user IDs (Look for 200 responses): `curl -s -I -X GET http://wordpress.com/?author=1`
- You can try to enumerate users by querying the WordPress API on wp-json:  `curl http://wordpress/wp-json/wp/v2/users`
- Try logging in on /wp-login.php and analyze the responses to verify if a user exists.

Plugin Enumeration:

- `curl -s -X GET https://wordpress.com/ | grep -E 'wp-content/plugins/' | sed -E 's,href=|src=,THIIIIS,g' | awk -F "THIIIIS" '{print $2}' | cut -d "'" -f2`

 Theme Enumeration:
 
- `curl -s -X GET https://wordpress.com/ | grep -E 'wp-content/themes' | sed -E 's,href=|src=,THIIIIS,g' | awk -F "THIIIIS" '{print $2}' | cut -d "'" -f2`

Files & Directories Enumeration:

 - /wp-login.php (This is usually changed to /login.php for security)
 - /wp-admin/login.php
 - /wp-admin/wp-login.php
 - xmlrpc.php
 - /wp-content - Primary directory used to store plugins and themes.
 - /wp-content/uploads/ - Directory where uploaded files are stored (Usually prone to directory listing).
 - /wp-config.php

Wordpress Nmap Scripts:

- http-wordpress-brute - [(see args)](https://nmap.org/nsedoc/scripts/http-wordpress-brute.html)
- http-wordpress-enum - [(see args)](https://nmap.org/nsedoc/scripts/http-wordpress-enum.html)
- http-wordpress-users - [(see args)](https://nmap.org/nsedoc/scripts/http-wordpress-users.html)