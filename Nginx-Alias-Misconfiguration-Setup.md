# Nginx Aliases
Nginx has the ability to use aliases when navigating on an nginx website. An alias essentially sets a replacement name for a specified location on the web server. This allows users to browse to a location on the nginx web server, within the root web directory, by using a different name. For example, /alias/ may be an alias for /var/www/html/website/ and when browsing to <website_IP>/alias on a webpage, they will be shown the /var/www/html/website/ page.

To configure an alias in Nginx, edit the configuration file, /etc/nginx/sites-enabled/default. In this file, code similar to the following can be added:
```
location /aliasName/ {

Alias /var/www/html/website/;
}
```

It is important to note that the location specified is relative to the root directory for nginx, which is often /var/www/html by default. Therefore, “location /aliasName/” would mean /var/www/html/aliasName. 

# Alias Misconfiguration
Aliases on Nginx can be easily misconfigured, which can lead to a path traversal vulnerability on the web server. A simple misconfiguration that we set in this lab is that for the location specification, we left out the ending “/”. For example:

```location /aliasName/ {``` becomes ```location /aliasName {```

What this does is allows for path traversal due to there being room for interpretation at the end of the location path. The limit to this is that the directory can only be traversed backwards by one step. 


## Our Setup
The following screenshot shows our alias configuration:

![image](https://user-images.githubusercontent.com/70924115/235384537-99ee44fd-0022-4666-8ba1-fba4df8df526.png)


When someone navigates to 172.16.50.3/website, they are taken to /var/www/html/zabijah/, which displays the web page. Since there is a misconfiguration, a user could use 172.16.50.3/website../ to enter the /var/www/html directory. They won’t be able to read the html folder directly, but they can access files within it or within any subdirectories. The following screenshot shows an example of this:

![image](https://user-images.githubusercontent.com/70924115/235384590-3bf32d11-f1bc-43f6-b827-b3d94a76c83b.png)

## PHP on Nginx:
- To install php for use with Nginx, use the command ```sudo apt-get install php8.1-fpm -y```
- Ensure that PHP is running with the command ```sudo systemctl status php8.1-fpm```
- Next, update the /etc/nginx/sites-enabled/default file by addind "index.php" to the list of index files.
- Restart nginx using ```systemctl resatart nginx```

## Resources:
- https://www.acunetix.com/vulnerabilities/web/path-traversal-via-misconfigured-nginx-alias/
- https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Nginx-PHP-FPM-config-example