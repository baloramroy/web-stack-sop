# PHP-FPM (FastCGI Process Manager)

## 1. What is PHP-FPM?

In PHP, **FPM stands for FastCGI Process Manager**.

PHP-FPM is a process manager and FastCGI implementation for PHP. It allows PHP applications to execute independently of the web server.

In a typical production environment, PHP-FPM works alongside web servers such as Nginx.

To understand PHP-FPM, we first need to understand three things:

- **PHP:** A programming language used to develop dynamic web applications.
- **FastCGI:** A communication protocol that allows a web server to communicate with an external application process.
- **Process Manager:** A system that manages application processes, including starting, stopping, monitoring, and reusing them.

PHP-FPM combines FastCGI communication with PHP process management.

### Why Is PHP-FPM Separate from Nginx?

Think of Nginx as a **request handler** and PHP-FPM as a **PHP code executor**.

- **Nginx:** Receives HTTP requests, serves static content, and forwards PHP requests.
- **PHP-FPM:** Executes PHP scripts and sends the generated output back to Nginx.

Nginx does not have a built-in PHP execution engine. That's why it delegates PHP execution to PHP-FPM using the **FastCGI protocol**.

**In simple terms:**

- Nginx decides *where the request should go*.
- PHP-FPM decides *how the PHP code should be executed*.

---

## 2. Why do we use PHP-FPM?

PHP-FPM provides several important capabilities.

### 2.1 Process Management

PHP-FPM maintains a pool of PHP processes that are ready to handle incoming requests.

Instead of starting a completely new PHP process for every request, PHP-FPM can reuse existing processes.

This reduces process creation overhead.

### 2.2 Performance and Concurrency

PHP-FPM can maintain multiple PHP worker processes.

Each worker can execute a PHP request independently.

For example, if PHP-FPM has five available workers, it can execute up to five PHP requests concurrently, assuming sufficient resources and no other limiting factors.

Additional requests may need to wait until a worker becomes available.

### 2.3 Resource Management

PHP-FPM allows administrators to configure:

- Maximum number of child processes.
- Minimum and maximum idle processes.
- Maximum requests handled by each child.
- Request execution time limits.
- Per-pool PHP configuration.

These controls help prevent PHP applications from consuming unlimited server resources.

### 2.4 Process Isolation

PHP-FPM supports multiple pools.

Each pool can run under a different Linux user and group.

For example:

- Website A runs under `site_a`.
- Website B runs under `site_b`.

This helps prevent one website from accessing another website's files when filesystem permissions are configured correctly.

### 2.5 Independent Service

PHP-FPM runs as a separate system service.

This means:

- Nginx can restart independently.
- PHP-FPM can restart independently.
- PHP-FPM configuration can be changed without rebuilding Nginx.
- PHP execution is separated from HTTP request handling.

---

## 3. Understanding PHP-FPM Architecture

Before understanding how PHP-FPM works with Nginx, we need to understand its internal architecture.

PHP-FPM generally consists of two important process types:

1. Master Process
2. Child Processes (PHP Workers)

### 3.1 Master Process

The Master Process is the main PHP-FPM process.

Its responsibility is to manage the PHP-FPM service and its child processes.

The Master Process handles tasks such as:

- Reading PHP-FPM configuration.
- Creating and managing PHP-FPM pools.
- Starting child processes.
- Monitoring child processes.
- Recreating child processes when necessary.
- Handling graceful reloads and shutdowns.

The Master Process does not normally execute PHP application requests itself.

Its primary responsibility is process management.

### 3.2 Child Processes

Child processes are individual operating-system processes created and managed by the Master Process.

These processes execute PHP application requests.

Each child process:

- Runs independently.
- Belongs to a PHP-FPM pool.
- Executes PHP scripts.
- Handles requests assigned to it.
- Returns the execution result to the web server.

PHP-FPM creates and manages these processes according to the configured process management mode.

### 3.3 What is a PHP Worker?

A PHP Worker is a child process responsible for executing PHP application requests.

In PHP-FPM terminology, the worker and child process generally refer to the same process when discussing request execution.

For example:

If PHP-FPM creates five child processes, it has five PHP workers available to execute requests.

**Important distinction:**

- Child Process describes the process from the operating-system and process-management perspective.
- PHP Worker describes the role that process performs: executing PHP requests.

They are not two separate types of processes.

### 3.4 Master Process vs Child Process vs PHP Worker

| Component | Responsibility |
|---|---|
| Master Process | Manages PHP-FPM and its child processes |
| Child Process | An individual OS process created by the master |
| PHP Worker | The request-execution role performed by a child process |

### 3.5 PHP-FPM Architecture Diagram

```text
             PHP-FPM Service
                    |
                    |
             Master Process
                    |
          Manages Child Processes
                    |
       +------------+------------+
       |            |            |
    Child 1      Child 2      Child 3
       |            |            |
    Worker 1     Worker 2     Worker 3
       |            |            |
    PHP Code     PHP Code     PHP Code
    Execution    Execution    Execution
```

In this example, the PHP-FPM Master Process manages three child processes.

All three child processes can execute PHP requests independently.

---

## 4. How PHP-FPM Handles Multiple Requests

Let's understand this with a practical example.

Suppose your PHP-FPM pool has three workers.

```text
PHP-FPM Pool
-------------------------
Worker 1
Worker 2
Worker 3
-------------------------
```

Now, four HTTP requests arrive at almost the same time.

```text
Request 1
Request 2
Request 3
Request 4
```

PHP-FPM distributes the requests to available workers.

```text
Request 1 ------> Worker 1
Request 2 ------> Worker 2
Request 3 ------> Worker 3
Request 4 ------> Waiting Queue
```

The first three requests execute simultaneously.

The fourth request waits until one of the workers becomes available.

For example:

```text
Worker 2 finishes Request 2
           |
           v
Worker 2 becomes available
           |
           v
Worker 2 receives Request 4
```

This is how PHP-FPM handles concurrent PHP requests.

**Important:** A PHP-FPM worker normally processes one request at a time. It is not a multi-threaded PHP request handler.

---

## 5. Understanding PHP-FPM Pools

A PHP-FPM pool is a group of PHP child processes configured to serve PHP requests under a particular configuration.

Each pool can have its own:

- Linux user and group.
- Listening socket or TCP address.
- Process management settings.
- Maximum number of child processes.
- PHP configuration overrides.
- Security restrictions.

For example, imagine hosting two websites on the same server.

```text
                  PHP-FPM
                     |
          +----------+----------+
          |                     |
       Pool A                 Pool B
          |                     |
     User: site_a          User: site_b
          |                     |
      Website A             Website B
          |                     |
      Workers               Workers
```

This allows websites to have separate execution environments.

### Example pool configuration files

Depending on the Linux distribution, PHP-FPM pool configurations are commonly located in:

```text
/etc/php-fpm.d/
```

Or:

```text
/etc/php/<version>/fpm/pool.d/
```

Example:

```text
www.conf
site_a.conf
site_b.conf
```

Each configuration file defines a separate pool.

---

## 6. How PHP-FPM Manages Its Workers

PHP-FPM provides three process management modes.

### 6.1 Static

In static mode, PHP-FPM always maintains a fixed number of child processes.

Example:

```ini
pm = static
pm.max_children = 10
```

This means PHP-FPM maintains ten child processes.

Advantages:
- Predictable resource allocation.
- No need to dynamically create workers under normal operation.

Disadvantages:
- Workers remain allocated even during low traffic.
- Can consume unnecessary memory.

### 6.2 Dynamic

In dynamic mode, PHP-FPM adjusts the number of child processes based on demand.

Example:

```ini
pm = dynamic

pm.max_children = 20
pm.start_servers = 5
pm.min_spare_servers = 3
pm.max_spare_servers = 8
```

Explanation:

| Setting | Meaning |
|---|---|
| pm.max_children | Maximum number of child processes |
| pm.start_servers | Number of children created when PHP-FPM starts |
| pm.min_spare_servers | Minimum number of idle children |
| pm.max_spare_servers | Maximum number of idle children |

This mode is useful for general-purpose production workloads.

### 6.3 Ondemand

In ondemand mode, PHP-FPM creates child processes only when requests arrive.

Example:

```ini
pm = ondemand

pm.max_children = 20
pm.process_idle_timeout = 10s
```

Explanation:

- PHP-FPM starts with no child processes.
- When requests arrive, it creates workers.
- When workers remain idle for the configured duration, they are terminated.
- PHP-FPM maintains the configured maximum number of children.

This mode can be useful for applications with infrequent traffic.

---

## 7. How Nginx Works with PHP-FPM

Now let's understand the most important part: how Nginx and PHP-FPM work together.

First, remember their responsibilities.

### Nginx

Nginx is a web server and reverse proxy.

Its responsibilities include:

- Accepting incoming HTTP and HTTPS connections.
- Handling HTTP requests.
- Serving static files such as HTML, CSS, JavaScript, and images.
- Applying routing rules.
- Forwarding PHP requests to PHP-FPM.

Nginx does not execute PHP code itself.

### PHP

PHP is the programming language and runtime used to execute application code.

For example:

```php
<?php

echo "Hello from PHP";

?>
```

PHP executes the code and produces an output.

### PHP-FPM

PHP-FPM manages the PHP processes and provides the FastCGI interface through which Nginx can request PHP execution.

It receives PHP execution requests, assigns them to available child processes, and returns the results.

---

## 8. Nginx and PHP-FPM Communication

Nginx communicates with PHP-FPM using the FastCGI protocol.

There are two common ways to establish this communication.

### 8.1 Unix Domain Socket

Example:

```text
/run/php/php-fpm.sock
```

Nginx communicates with PHP-FPM through a local socket file.

Advantages:
- No TCP networking overhead.
- Suitable for services running on the same server.
- Filesystem permissions can control access.

### 8.2 TCP Socket

Example:

```text
127.0.0.1:9000
```

Nginx communicates with PHP-FPM over TCP.

Advantages:
- Useful when PHP-FPM runs on a different server.
- Useful for containerized or distributed environments.
- Easier to use across network boundaries.

For a single-server Nginx and PHP-FPM installation, a Unix socket is a common choice.

---

## 9. Complete Nginx + PHP-FPM Request Lifecycle

Let's understand what happens when a user visits a PHP website.

Suppose the user requests:

```text
https://example.com/index.php
```

### Step 1: Browser Sends HTTP Request

The browser sends an HTTP request to the server.

```text
Browser
   |
   | HTTP/HTTPS Request
   v
Server
```

### Step 2: Nginx Receives the Request

Nginx listens for incoming HTTP/HTTPS connections.

It checks its configuration to determine how to handle the requested resource.

For example:

- CSS file: Serve directly.
- JavaScript file: Serve directly.
- Image: Serve directly.
- PHP file: Forward to PHP-FPM.

### Step 3: Nginx Identifies a PHP Request

Nginx matches the request against its PHP location configuration.

For example:

```nginx
location ~ \.php$ {
    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    fastcgi_pass unix:/run/php/php-fpm.sock;
}
```

This tells Nginx to forward matching PHP requests to PHP-FPM.

### Step 4: Nginx Sends a FastCGI Request

Nginx sends a FastCGI request to PHP-FPM.

The request includes information such as:

- Script filename.
- Request method.
- Query string.
- Request URI.
- Content type.
- Request body, when applicable.
- Other FastCGI parameters.

For example:

```text
SCRIPT_FILENAME=/var/www/html/index.php
REQUEST_METHOD=GET
REQUEST_URI=/index.php
QUERY_STRING=
```

The script filename tells PHP-FPM which PHP file needs to be executed.

### Step 5: PHP-FPM Receives the Request

PHP-FPM receives the FastCGI request through its configured socket.

The Master Process manages the worker pool.

An available child process receives the request for execution.

### Step 6: PHP Worker Executes the Script

The PHP worker executes the requested PHP script.

For example:

```php
<?php

echo "<h1>Hello World</h1>";

?>
```

The PHP runtime executes the code and generates the output.

If the application needs external resources, such as a database or an API, the PHP code can communicate with those services.

### Step 7: PHP-FPM Returns the Response

After execution, the PHP worker returns the result through the FastCGI interface.

PHP-FPM sends the response back to Nginx.

The response contains the output generated by PHP and relevant response headers.

### Step 8: Nginx Sends the HTTP Response

Nginx receives the FastCGI response.

It processes the response and sends the final HTTP response to the browser.

```text
Browser
   |
   | HTTP Request
   v
 Nginx
   |
   | FastCGI Request
   v
PHP-FPM
   |
   v
PHP Worker
   |
   v
Execute PHP Script
   |
   v
PHP-FPM
   |
   | FastCGI Response
   v
 Nginx
   |
   | HTTP Response
   v
Browser
```

This is the complete request lifecycle.

---

## 10. Static Files vs PHP Files: What Does Nginx Do?

One important thing to understand is that Nginx does not forward every request to PHP-FPM.

Nginx can serve static files directly.

For example:

| Requested Resource | Handled By |
|---|---|
| index.html | Nginx |
| style.css | Nginx |
| app.js | Nginx |
| logo.png | Nginx |
| index.php | PHP-FPM (through Nginx) |
| api.php | PHP-FPM (through Nginx) |

This separation reduces unnecessary PHP execution.

For example, if a user requests a CSS file, there is no reason to involve PHP-FPM.

Nginx can simply read the file from the filesystem and return it.

---

## 11. Important PHP-FPM Configuration Settings

Some important settings you should understand before configuring a production server:

| Setting | Purpose |
|---|---|
| listen | Defines the socket or TCP address |
| user | Linux user for child processes |
| group | Linux group for child processes |
| pm | Process management mode |
| pm.max_children | Maximum number of child processes |
| pm.start_servers | Initial child processes in dynamic mode |
| pm.min_spare_servers | Minimum idle children in dynamic mode |
| pm.max_spare_servers | Maximum idle children in dynamic mode |
| pm.max_requests | Maximum requests handled by each child before recycling |
| request_terminate_timeout | Maximum allowed execution time for a request |

Example:

```ini
[www]

user = www-data
group = www-data

listen = /run/php/php-fpm.sock

pm = dynamic

pm.max_children = 20
pm.start_servers = 5
pm.min_spare_servers = 3
pm.max_spare_servers = 8

pm.max_requests = 500
```

Note: This is an illustrative configuration. The actual user, socket path, and process limits depend on your Linux distribution and server resources.

---

## 12. Common PHP-FPM Commands

Check PHP-FPM status:

```bash
systemctl status php-fpm
```

Start PHP-FPM:

```bash
systemctl start php-fpm
```

Stop PHP-FPM:

```bash
systemctl stop php-fpm
```

Restart PHP-FPM:

```bash
systemctl restart php-fpm
```

Reload PHP-FPM:

```bash
systemctl reload php-fpm
```

Check running PHP-FPM processes:

```bash
ps aux | grep php-fpm
```

Check listening sockets:

```bash
ss -lx | grep php
```

For TCP listeners:

```bash
ss -lntp | grep php
```

Validate PHP-FPM configuration:

```bash
php-fpm -t
```

The executable name and service name may include the PHP version on some distributions.

---

## 13. PHP-FPM vs Apache mod_php

Traditionally, Apache could execute PHP directly through the mod_php module.

PHP-FPM provides an alternative architecture where PHP runs as a separate service.

| Feature | PHP-FPM | mod_php |
|---|---|---|
| PHP execution | Separate processes | Inside Apache processes |
| Process management | PHP-FPM | Apache |
| Works with Nginx | Yes | No, not directly |
| Per-pool configuration | Yes | No equivalent FPM pools |
| Process isolation | Configurable per pool | Depends on Apache architecture |
| Production usage | Common modern approach | Legacy or specialized setups |

PHP-FPM is generally preferred for modern Nginx-based PHP deployments.

---

## 14. When Should You Use PHP-FPM?

PHP-FPM is a good choice when:

- You are using Nginx.
- You are hosting PHP applications.
- You need separate PHP process management.
- You need multiple PHP execution pools.
- You want to control PHP worker resource consumption.
- You want to separate web-server responsibilities from PHP execution.

---

## 15. Final Summary

Remember these responsibilities:

| Component | Main Responsibility |
|---|---|
| Nginx | Receives HTTP requests and serves static content or forwards PHP requests |
| FastCGI | Communication protocol between Nginx and PHP-FPM |
| PHP-FPM | Manages PHP processes and handles FastCGI requests |
| Master Process | Manages PHP-FPM child processes |
| Child Process / PHP Worker | Executes PHP application requests |
| PHP Runtime | Executes PHP code |

**One-line summary:**

PHP-FPM is a FastCGI-based process manager that maintains PHP worker processes, executes PHP application requests independently of the web server, and communicates with Nginx through FastCGI.
