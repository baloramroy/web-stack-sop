# **Part 2: Nginx + PHP-FPM Integration**

In Part 1, we learned what PHP-FPM is, how its Master Process manages child processes (PHP workers), and how PHP-FPM executes PHP applications.

Now we're going to learn how to integrate **Nginx with PHP-FPM**, understand the configuration behind that integration, and eventually build a secure configuration suitable for a production server.

The most important thing to understand in this part is:

**Nginx handles HTTP requests, while PHP-FPM handles PHP execution. FastCGI is the communication protocol connecting them.**

## **1. Understanding the architecture**

Before writing any configuration, let's understand the responsibilities of each component.

**Client / Browser**

Sends HTTP or HTTPS requests

HTTP / HTTPS

**Nginx**

Accepts requests, handles routing, serves static files and forwards PHP requests.

Static files → Served directly

PHP files → Forwarded to PHP-FPM

FastCGI

**PHP-FPM**

Receives FastCGI requests and assigns them to available PHP workers.

PHP-FPM Worker Pool

Worker 1

Worker 2

Worker 3

Workers execute PHP application code.

FastCGI response returns to Nginx

**Nginx sends HTTP response to browser**

Notice that PHP-FPM doesn't replace Nginx, and Nginx doesn't replace PHP-FPM. They have different responsibilities.

## **2. Understanding how Nginx handles different requests**

Suppose your website has the following files:

```
/var/www/example.com/
│
├── index.php
├── about.php
│
├── assets/
│   ├── style.css
│   ├── app.js
│   └── logo.png
│
└── uploads/
    └── document.pdf
```

When a browser requests these resources, Nginx handles them differently.

| Request                 | Handler | Reason                 |
| ----------------------- | ------- | ---------------------- |
| `/assets/style.css`     | Nginx   | Static file            |
| `/assets/app.js`        | Nginx   | Static file            |
| `/assets/logo.png`      | Nginx   | Static file            |
| `/uploads/document.pdf` | Nginx   | Static file            |
| `/index.php`            | PHP-FPM | Requires PHP execution |
| `/about.php`            | PHP-FPM | Requires PHP execution |

For static files, Nginx reads the file from the filesystem and returns it to the browser.

For PHP files, Nginx forwards the request to PHP-FPM using FastCGI.

**Important:** Nginx does not simply send every request to PHP-FPM. Only requests matching the PHP execution rules should be forwarded.

## **3. Understanding FastCGI**

FastCGI is a communication protocol that allows a web server to communicate with an external application process.

In our architecture:

- Nginx is the FastCGI client.
- PHP-FPM is the FastCGI server.
- PHP-FPM receives the request and assigns it to a PHP worker.
- The worker executes the PHP script.
- The response travels back to Nginx through FastCGI.

### **What information does Nginx send?**

Nginx needs to tell PHP-FPM what to execute and provide the request information.

For example:

```
SCRIPT_FILENAME=/var/www/example.com/index.php
REQUEST_METHOD=GET
REQUEST_URI=/index.php
QUERY_STRING=
SERVER_PROTOCOL=HTTP/1.1
```

These are FastCGI parameters.

They are important because PHP-FPM needs to know which script to execute and what HTTP request it is handling.

## **4. Understanding Nginx Configuration**

Nginx uses configuration files to determine how incoming requests should be handled.

A typical Nginx installation has a configuration structure similar to this:

```
/etc/nginx/
│
├── nginx.conf
│
├── conf.d/
│   └── example.com.conf
│
├── sites-available/
│   └── example.com
│
└── sites-enabled/
    └── example.com
```

The exact structure depends on the Linux distribution and how Nginx was installed.

Let's understand the important configuration directives.

### **4.1&#x20;**`server`

The `server` block defines a virtual server (commonly called a server block).

It tells Nginx how to handle requests for a particular domain or IP address.

```
server {
    listen 80;
    server_name example.com www.example.com;
}
```

Explanation:

| Directive     | Purpose                                               |
| ------------- | ----------------------------------------------------- |
| `listen`      | Defines the port and address Nginx listens on         |
| `server_name` | Defines the domain names handled by this server block |

Here, Nginx handles HTTP requests for `example.com` and `www.example.com` on port 80.

### **4.2&#x20;**`root`

The `root` directive defines the document root of the website.

```
root /var/www/example.com/public;
```

This tells Nginx where the website's files are located.

For example:

```
/var/www/example.com/public/
│
├── index.php
├── about.php
└── assets/
    └── style.css
```

When the browser requests:

```
https://example.com/assets/style.css
```

Nginx looks for:

```
/var/www/example.com/public/assets/style.css
```

**Important:** The document root should normally point to the application's public directory, not its entire project directory.

This prevents users from directly requesting application source files, configuration files, and other internal resources.

### **4.3&#x20;**`index`

The `index` directive defines which files Nginx should look for when a request targets a directory.

```
index index.php index.html;
```

For example, when someone visits:

```
https://example.com/
```

Nginx looks for the configured index files in the document root.

If `index.php` is selected, Nginx internally redirects the request to that URI, which can then match the PHP location and be forwarded to PHP-FPM.

### **4.4&#x20;**`location`

The `location` directive determines how Nginx handles a particular URI.

Example:

```
location /assets/ {
    # Rules for static assets
}
```

Another example:

```
location ~ \.php$ {
    # Rules for PHP requests
}
```

The first matches a URI prefix, while the second uses a regular expression to match PHP file paths.

Nginx has different location-matching rules and priorities. This is important because an incorrect location configuration can cause requests to be handled by the wrong block.

You can learn more in the official [Nginx request processing documentation](https://nginx.org/en/docs/http/request_processing.html?utm_source=chatgpt.com).

## **5. Understanding the Important FastCGI Directives**

Now we reach the most important part of the integration.

Consider this configuration:

```
location ~ \.php$ {

    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    fastcgi_pass unix:/run/php/php-fpm.sock;

}
```

Let's understand each directive.

### **5.1&#x20;**`fastcgi_pass`

This directive tells Nginx where the FastCGI application server is located.

Example using a Unix socket:

```
fastcgi_pass unix:/run/php/php-fpm.sock;
```

Example using TCP:

```
fastcgi_pass 127.0.0.1:9000;
```

This is how Nginx establishes communication with PHP-FPM.

The address must match the `listen` setting configured in the PHP-FPM pool.

For example, if PHP-FPM has:

```
listen = /run/php/php-fpm.sock
```

Then Nginx should have:

```
fastcgi_pass unix:/run/php/php-fpm.sock;
```

If these addresses do not match, Nginx cannot connect to PHP-FPM.

### **5.2&#x20;**`fastcgi_param`

The `fastcgi_param` directive passes information from Nginx to PHP-FPM.

Example:

```
fastcgi_param REQUEST_METHOD $request_method;
```

This tells PHP-FPM which HTTP method was used.

Other parameters include:

| Parameter         | Purpose                                    |
| ----------------- | ------------------------------------------ |
| `SCRIPT_FILENAME` | Absolute filesystem path of the PHP script |
| `REQUEST_METHOD`  | HTTP method, such as GET or POST           |
| `REQUEST_URI`     | Original request URI                       |
| `QUERY_STRING`    | Query string from the URL                  |
| `CONTENT_TYPE`    | Request content type                       |
| `CONTENT_LENGTH`  | Request body length                        |
| `SERVER_PROTOCOL` | HTTP protocol version                      |

These parameters provide PHP with the information needed to process the incoming request.

### **5.3&#x20;**`include fastcgi_params`

Instead of manually defining every FastCGI parameter, Nginx allows us to include a predefined configuration file.

```
include fastcgi_params;
```

This file typically contains common FastCGI parameters.

Its exact contents can vary between distributions.

You may also encounter:

```
include fastcgi.conf;
```

Both files provide FastCGI parameters, but their contents can differ. In many distributions, `fastcgi.conf` also defines `SCRIPT_FILENAME`.

**Important:** Do not blindly include both files or define the same parameters multiple times. Inspect your installed files and ensure `SCRIPT_FILENAME` is correctly defined.

### **5.4&#x20;**`SCRIPT_FILENAME`

This is one of the most important parameters in the entire integration.

```
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

It tells PHP-FPM the actual filesystem location of the PHP file that needs to be executed.

Let's break it down.

`$document_root`

This variable contains the configured document root.

For example:

```
/var/www/example.com/public
```

`$fastcgi_script_name`

This variable contains the script name derived from the request URI.

For example:

```
/index.php
```

Nginx combines them:

```
$document_root
        +
$fastcgi_script_name
        =
/var/www/example.com/public/index.php
```

This final path is sent to PHP-FPM as `SCRIPT_FILENAME`.

PHP-FPM uses it to locate the script for execution.

Without a correct `SCRIPT_FILENAME`, PHP-FPM may not find the requested PHP script.

### **5.5&#x20;**`try_files`

The `try_files` directive checks whether a requested file or directory exists.

Example:

```
try_files $uri =404;
```

This means:

1. Check whether the requested file exists.
2. If it exists, continue processing the request.
3. If it does not exist, return HTTP 404.

Why is this important?

Imagine someone requests:

```
https://example.com/admin-secret.php
```

But the file does not exist.

Without an existence check, Nginx could forward the request to PHP-FPM, which would then have to deal with a nonexistent script.

Using `try_files` prevents forwarding nonexistent PHP scripts.

For a simple PHP website, this is a useful safeguard.

## **6. Unix Socket vs TCP Socket**

Nginx and PHP-FPM need an endpoint through which they can communicate.

There are two common options.

### **Option A: Unix Domain Socket**

Common choice for same-server deployments

```
listen = /run/php/php-fpm.sock
```

PHP-FPM creates a socket file on the server.

Nginx connects to it:

```
fastcgi_pass unix:/run/php/php-fpm.sock;
```

Communication happens locally through the operating system rather than through a TCP network connection.

Advantages:

- No network port needs to be opened.
- Suitable for Nginx and PHP-FPM on the same server.
- Socket permissions can control which users can connect.

Disadvantages:

- Both services need access to the same filesystem namespace.
- Socket ownership and permissions must be configured correctly.
- It is not directly suitable for communication between different servers.

### **Option B: TCP Socket**

```
listen = 127.0.0.1:9000
```

Nginx connects using:

```
fastcgi_pass 127.0.0.1:9000;
```

Here, PHP-FPM listens on TCP port 9000, and Nginx communicates with it over the loopback interface.

Advantages:

- Easy to configure.
- Useful for containerized deployments.
- Can support communication across separate machines when appropriately secured.

Disadvantages:

- Introduces TCP networking overhead.
- Requires careful network access restrictions.

**Security recommendation:** Never expose PHP-FPM directly to an untrusted network. For a same-server TCP configuration, bind it to `127.0.0.1`, not `0.0.0.0`. PHP's documentation explicitly warns against exposing FPM to untrusted clients.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.php.net\&sz=32)

Manual+1



### **Comparison**

| Feature                | Unix Socket           | TCP Socket                      |
| ---------------------- | --------------------- | ------------------------------- |
| Communication          | Local socket          | TCP                             |
| Network port           | Not required          | Required                        |
| Same server            | Yes                   | Yes                             |
| Different servers      | No                    | Yes                             |
| Filesystem permissions | Yes                   | No                              |
| Network firewall       | Not needed for socket | Relevant                        |
| Typical use            | Single-server setup   | Containers or distributed setup |

For our initial production setup, we will use a Unix socket.

## **7. Configuring PHP-FPM to Accept Nginx Connections**

Before configuring Nginx, we need to make sure PHP-FPM is listening on the correct socket.

Find the PHP-FPM pool configuration.

Common locations include:

```
/etc/php-fpm.d/www.conf
```

Or:

```
/etc/php/8.3/fpm/pool.d/www.conf
```

Open the configuration:

```
sudo nano /etc/php-fpm.d/www.conf
```

Find the `listen` directive:

```
listen = /run/php/php-fpm.sock
```

Next, configure socket permissions.

```
listen.owner = www-data
listen.group = www-data
listen.mode = 0660
```

These settings mean:

- `listen.owner`: Owner of the socket file.
- `listen.group`: Group associated with the socket.
- `listen.mode`: Socket permissions.

The Nginx worker process must have permission to connect to this socket.

**Important:** `www-data` is commonly used on Debian and Ubuntu. Other distributions may use `nginx` or another service account.

Check the Nginx worker user:

```
ps -eo user,group,comm | grep nginx
```

Make sure the socket ownership and group permissions allow that user to connect.

Do not solve socket permission problems by setting permissions to `0777`.

After changing PHP-FPM configuration, validate and restart or reload the service as appropriate.

```
sudo php-fpm -t
sudo systemctl restart php-fpm
```

The executable and service names may be version-specific.

## **8. Building a Complete Nginx + PHP-FPM Configuration**

Now let's combine everything.

We will create a simple PHP website with the following directory structure:

```
/var/www/example.com/
│
├── public/
│   ├── index.php
│   ├── about.php
│   │
│   ├── assets/
│   │   ├── style.css
│   │   └── app.js
│   │
│   └── uploads/
│
├── app/
│   └── application.php
│
├── config/
│   └── application.php
│
└── vendor/
```

Notice that the `public` directory is our document root.

The `app`, `config`, and `vendor` directories are outside the public directory. This helps prevent direct HTTP access to application internals.

### **8.1 Create the Nginx server block**

On a Debian/Ubuntu-style installation, create:

```
sudo nano /etc/nginx/sites-available/example.com
```

Add the following configuration:

```
server {

    listen 80;
    server_name example.com www.example.com;

    root /var/www/example.com/public;
    index index.php index.html;

    # Maximum allowed request body size
    client_max_body_size 10M;

    # Handle website requests
    location / {
        try_files $uri $uri/ =404;
    }

    # Prevent execution of PHP files in uploads
    location ~* ^/uploads/.*\.php(?:/|$) {
        deny all;
    }

    # Execute PHP files through PHP-FPM
    location ~ \.php$ {

        # Check whether the PHP file exists
        try_files $uri =404;

        # Pass request information to PHP-FPM
        include fastcgi_params;

        # Absolute path of the PHP script
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        # PHP-FPM Unix socket
        fastcgi_pass unix:/run/php/php-fpm.sock;

    }

    # Deny access to hidden files
    location ~ /\.(?!well-known).* {
        deny all;
    }

}
```

This is an illustrative baseline, not a universal drop-in configuration. Verify your actual socket path, installed FastCGI parameter files, and application routing before deploying it.

### **8.2 Understanding the configuration**

Let's understand the important parts.

**Server configuration:**

```
listen 80;
server_name example.com www.example.com;
```

Nginx accepts HTTP requests for the specified domains.

**Document root:**

```
root /var/www/example.com/public;
```

Nginx serves files from the `public` directory.

**Default index:**

```
index index.php index.html;
```

Nginx looks for these files when a directory is requested.

**Static file handling:**

```
location / {
    try_files $uri $uri/ =404;
}
```

Nginx checks whether the requested file or directory exists. If neither exists, it returns 404.

**PHP execution protection:**

```
location ~* ^/uploads/.*\.php(?:/|$) {
    deny all;
}
```

This prevents PHP execution from the uploads directory.

**PHP-FPM integration:**

```
location ~ \.php$ {
    try_files $uri =404;

    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    fastcgi_pass unix:/run/php/php-fpm.sock;
}
```

This is the actual integration between Nginx and PHP-FPM.

**Hidden-file protection:**

```
location ~ /\.(?!well-known).* {
    deny all;
}
```

This blocks access to hidden files and directories, while allowing paths under `.well-known`, which are commonly needed for certificate validation.

### **8.3 Enable the website**

On Debian/Ubuntu:

```
sudo ln -s /etc/nginx/sites-available/example.com \
/etc/nginx/sites-enabled/
```

Check the Nginx configuration:

```
sudo nginx -t
```

If the configuration is valid, reload Nginx:

```
sudo systemctl reload nginx
```

Check its status:

```
sudo systemctl status nginx
```

### **8.4 Create a PHP test file**

Create:

```
sudo nano /var/www/example.com/public/index.php
```

Add:

```
<?php

echo "Hello from PHP-FPM!";

?>
```

Now visit:

```
http://example.com/
```

If everything is configured correctly, you should see:

```
Hello from PHP-FPM!
```

This confirms that Nginx successfully forwarded the request to PHP-FPM and PHP executed the script.

## **9. Understanding How Nginx Finds the PHP File**

Let's walk through an actual example.

Suppose a browser requests:

```
http://example.com/about.php
```

Our Nginx configuration contains:

```
root /var/www/example.com/public;
```

And:

```
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

Nginx resolves the variables as follows:

| Variable               | Resolved value                |
| ---------------------- | ----------------------------- |
| `$document_root`       | `/var/www/example.com/public` |
| `$fastcgi_script_name` | `/about.php`                  |

The resulting path is:

```
/var/www/example.com/public/about.php
```

Nginx sends this path to PHP-FPM.

PHP-FPM receives the FastCGI request and assigns it to an available worker.

The worker executes:

```
/var/www/example.com/public/about.php
```

This is why the `SCRIPT_FILENAME` parameter is so important.

**Remember:** The URL path and the filesystem path are not necessarily the same thing. Nginx maps the URL to a filesystem location using its configuration.

## **10. Understanding PHP Applications That Use a Front Controller**

So far, our configuration assumes that requested PHP files physically exist.

But many modern PHP applications use a different architecture called the **Front Controller Pattern**.

For example:

- Laravel
- Symfony
- CodeIgniter
- Custom MVC applications

In these applications, almost every request is handled by a single PHP entry point, usually:

```
index.php
```

Consider these URLs:

```
https://example.com/
https://example.com/about
https://example.com/products
https://example.com/api/users
```

There might not be physical files named `about`, `products`, or `api/users`.

Instead, the application routes these requests internally through `index.php`.

### **10.1 How does Nginx handle this?**

We change the main location block:

```
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

Let's break it down.

```
try_files $uri $uri/ /index.php?$query_string;
```

Nginx performs three checks:

1. Check whether the requested file exists.
2. Check whether the requested directory exists.
3. If neither exists, internally redirect to `index.php`, preserving the query string.

For example:

```
Request:

/products?id=10
```

If no matching file or directory exists, Nginx internally routes the request to:

```
/index.php?id=10
```

The PHP location then forwards `index.php` to PHP-FPM.

The application receives the request and determines what should happen.

### **10.2 Front Controller Configuration**

The relevant Nginx configuration becomes:

```
server {

    listen 80;
    server_name example.com;

    root /var/www/example.com/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~* ^/uploads/.*\.php(?:/|$) {
        deny all;
    }

    location ~ \.php$ {

        try_files $uri =404;

        include fastcgi_params;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        fastcgi_pass unix:/run/php/php-fpm.sock;

    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

}
```

The difference is the main `location /` block.

For a simple PHP website, we return 404 when a resource does not exist.

For a front-controller application, we redirect missing resources internally to `index.php`.

**Important:** This is an internal Nginx redirect, not an HTTP redirect sent to the browser.

The browser continues to display the original URL.

## **11. Security Considerations When Integrating Nginx and PHP-FPM**

A working integration is not necessarily a secure integration.

There are several things you should consider before using this configuration in production.

### **11.1 Never Execute Arbitrary PHP Files**

Avoid blindly forwarding every `.php` request to PHP-FPM.

At a minimum, check that the requested script exists:

```
try_files $uri =404;
```

Also consider restricting executable PHP files to known application entry points when your application architecture allows it.

### **11.2 Prevent PHP Execution in Upload Directories**

User-uploaded files should never be treated as executable application code.

For example:

```
location ~* ^/uploads/.*\.php(?:/|$) {
    deny all;
}
```

This is especially important when users can upload files.

If an attacker uploads a PHP script and the web server executes it, the attacker may gain the ability to execute code on your server.

### **11.3 Keep Application Files Outside the Public Directory**

Prefer:

```
/var/www/example.com/
│
├── app/
├── config/
├── vendor/
└── public/
    └── index.php
```

Rather than exposing the entire application directory through Nginx.

This reduces the risk of exposing sensitive application files.

### **11.4 Configure Proper File Permissions**

Do not use:

```
chmod -R 777 /var/www/example.com
```

This gives everyone read, write, and execute permissions where applicable.

Instead:

- Keep application source files owned by a deployment or application owner.
- Give PHP-FPM read access to application files.
- Grant write access only to directories that actually require it.
- Ensure Nginx can read static assets.
- Ensure Nginx can access the PHP-FPM socket.

The PHP-FPM pool user and Nginx worker user do not necessarily need to be identical.

### **11.5 Do Not Expose PHP-FPM Publicly**

For a same-server deployment, prefer:

```
listen = /run/php/php-fpm.sock
```

Or:

```
listen = 127.0.0.1:9000
```

Do not bind PHP-FPM to a publicly accessible address unless there is a carefully secured network architecture.

### **11.6 Do Not Expose PHP Source Code**

If PHP-FPM becomes unavailable, Nginx should return an error rather than serving PHP source code.

Do not configure a fallback that serves `.php` files as static content.

Keep the PHP execution rules explicit and test them before deployment.

PHP-FPM and Nginx security guidance: [PHP-FPM security documentation](https://www.php.net/install.fpm?utm_source=chatgpt.com).

## **12. Testing the Nginx + PHP-FPM Integration**

After configuring everything, we should verify that each component is working correctly.

### **12.1 Check PHP-FPM**

```
sudo systemctl status php-fpm
```

Check whether PHP-FPM is running.

### **12.2 Check the PHP-FPM socket**

```
ls -l /run/php/
```

You should see the configured socket file.

For example:

```
srw-rw---- www-data www-data php-fpm.sock
```

The owner and group depend on your configuration.

### **12.3 Check Nginx configuration**

```
sudo nginx -t
```

This checks the Nginx configuration syntax.

### **12.4 Check Nginx status**

```
sudo systemctl status nginx
```

### **12.5 Test the website**

```
curl -i http://example.com/
```

The `-i` option displays the HTTP response headers along with the response body.

### **12.6 Check PHP execution**

Create a temporary test file:

```
<?php

phpinfo();

?>
```

Save it as:

```
/var/www/example.com/public/info.php
```

Visit:

```
http://example.com/info.php
```

If PHP configuration information appears, PHP execution is working.

Important security note

Remove this file immediately after testing:

```
sudo rm /var/www/example.com/public/info.php
```

A public `phpinfo()` page exposes sensitive information about your PHP environment, configuration, extensions, and server paths.

## **13. Common Nginx + PHP-FPM Errors**

Here are some errors you may encounter when configuring the integration.

| Error                    | Possible cause                                     |
| ------------------------ | -------------------------------------------------- |
| 502 Bad Gateway          | Nginx cannot communicate with PHP-FPM              |
| 403 Forbidden            | File or directory permissions problem              |
| 404 Not Found            | Requested PHP script does not exist                |
| 404 from PHP application | Application routing problem                        |
| 504 Gateway Timeout      | PHP-FPM or application takes too long              |
| Primary script unknown   | Incorrect `SCRIPT_FILENAME` or inaccessible script |
| Connection refused       | PHP-FPM TCP listener is unavailable                |

### **13.1 502 Bad Gateway**

This is one of the most common problems.

Possible causes:

- PHP-FPM is not running.
- Incorrect socket path.
- Incorrect TCP port.
- Nginx cannot access the Unix socket.
- PHP-FPM failed to start.

Check:

```
sudo systemctl status php-fpm
```

Check the socket:

```
ls -l /run/php/
```

Check the Nginx error log:

```
sudo tail -f /var/log/nginx/error.log
```

### **13.2 Primary Script Unknown**

This usually indicates that PHP-FPM cannot locate the PHP script specified by `SCRIPT_FILENAME`, or cannot access it.

Check:

```
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

Verify that the resulting filesystem path actually exists.

Also check whether the PHP-FPM pool user has permission to read the file and traverse its parent directories.

### **13.3 Permission Denied**

This may happen when:

- Nginx cannot access the PHP-FPM socket.
- PHP-FPM cannot read the application files.
- PHP-FPM cannot write to an application storage directory.

Check the permissions:

```
namei -l /var/www/example.com/public/index.php
```

This displays permissions for every directory in the path.

### **13.4 Where to Find Logs**

Nginx logs commonly reside in:

```
/var/log/nginx/
```

Important files:

```
access.log
error.log
```

PHP-FPM logs may be located in:

```
/var/log/php-fpm/
```

Or another location defined in its configuration.

You can also inspect service logs:

```
sudo journalctl -u nginx -f
```

```
sudo journalctl -u php-fpm -f
```

The service name may differ depending on the distribution.

## **14. Complete Request Flow: Everything Together**

Let's put everything we learned into one final diagram.

## **Nginx + PHP-FPM request lifecycle**

1. **Browser sends HTTP request**

   Example: GET /index.php
2. **Nginx receives the request**

   Matches the domain and evaluates the location rules.
3. **Nginx determines the resource type**

   Static file → Nginx serves it directly. PHP file → Nginx forwards it to PHP-FPM.
4. **Nginx prepares FastCGI parameters**

   Includes SCRIPT_FILENAME, REQUEST_METHOD, REQUEST_URI and other request information.
5. **Nginx connects to PHP-FPM**

   Uses the configured Unix socket or TCP endpoint.
6. **PHP-FPM assigns an available worker**

   The Master Process manages the child processes that execute requests.
7. **PHP worker executes the application**

   The PHP runtime executes the requested script and generates output.
8. **PHP-FPM returns the FastCGI response**

   The result travels back to Nginx.
9. **Nginx returns the HTTP response**

   The browser receives the final response.

## **15. Important Concepts to Remember**

| Concept           | What you should remember                |
| ----------------- | --------------------------------------- |
| `server`          | Defines a virtual server                |
| `server_name`     | Matches the requested domain            |
| `root`            | Defines the website document root       |
| `index`           | Defines default index files             |
| `location`        | Defines request-handling rules          |
| `try_files`       | Checks file or directory existence      |
| `fastcgi_pass`    | Defines the PHP-FPM endpoint            |
| `fastcgi_param`   | Sends request information to PHP-FPM    |
| `SCRIPT_FILENAME` | Tells PHP-FPM which PHP file to execute |
| `fastcgi_params`  | Includes predefined FastCGI parameters  |
| Unix socket       | Local communication endpoint            |
| TCP socket        | Network communication endpoint          |


