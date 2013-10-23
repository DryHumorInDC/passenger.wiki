[Phusion Passenger](https://www.phusionpassenger.com) is an open source polyglot (multi-language) application server which integrates directly into Apache or Nginx. Since version 4.0.16, it has gained support for Node.js. By hosting Node.js on Phusion Passenger, the user gains the following advantages:

 * **Multitenancy**<br>
   Run multiple Node.js applications on a single server easily and without hassle.
 * **Process management and supervision**<br>
   Node.js processes are automatically started, and automatically restarted when they crash.
 * **Statistics and insight**<br>
   Phusion Passenger provides tools for inspecting the applications' status, such what requests they're currently processing, how many requests they've processed.
 * **Scaling**<br>
   Based on current traffic, Phusion Passenger can spawn more Node.js processes, or spin down some existing Node.js processes.
 * **Load balancing**<br>
   Phusion Passenger automatically load balances traffic across Node.js process. The load balancing mechanism utilizes a smart "first-available" selection algorithm to avoid problems caused by slow requests.
 * **I/O security**<br>
   Node.js is automatically put behind a buffering web server, such as Apache or Nginx, which preprocesses and postprocesses HTTP requests and responses. This protects the Node.js app against slow-client attacks such as Slowloris. It also provides a secure environment which sanitizes HTTP headers, to protect against vulnerabilities in the app's HTTP parser.
 * **System security**<br>
   Node.js processes are automatically started as the user which owns the app. This allows the OS to separate their privileges, so that a vulnerability in one app does not affect another.
 * **Static file acceleration**<br>
   Static files are directly served by the web server (Apache/Nginx), not by Node.js. This offloads the Node.js application from handling those things.
 * **System integration and less moving parts**<br>
   Phusion Passenger fully integrates Node.js with the web server (Apache/Nginx), so that in most cases the administrator only has to deal with the web server and with centralized Phusion Passenger management tools, instead of dealing with each app individually. Note that the integration we talk about here pertains to usability only. Under the hood, each Node.js application is still its own OS process, and does not run in the web server's address space.

About Phusion Passenger:

 * Website: https://www.phusionpassenger.com/
 * Documentation: https://www.phusionpassenger.com/support
 * Support resources: https://www.phusionpassenger.com/support
 * Github (open source version): https://github.com/phusion/passenger

## Caveats and limitations

Phusion Passenger's support for Node.js is limited to HTTP and WebSockets. Arbitrary TCP services are not fully supported, but see "Arbitrary TCP services" to learn how to make that work. Support for WebSockets requires Nginx >= 1.4.0. At present, it is unknown whether WebSockets work when using Apache.

## Structure

A Node.js app in Phusion Passenger must follow this structure.

```
application directory
  |
  +-- app.js
  |
  +-- public/
  |
  +-- tmp/
```

`app.js` is the entry point of your application. Phusion Passenger starts your application by loading that file. It must register a request handler, as documented later.

The `public` directory contains static files. All files in this directory are automatically served by the web server. For example, if there's a file `public/foo.jpg`, then any requests to `/foo.jpg` will be handled by the web server, and never passed to the application.

The `tmp` directory can be used by the application, but is also used by Phusion Passenger for restarting the application. By touching the file `tmp/restart.txt`, Phusion Passenger will restart the application on the next request. This seemingly strange mechanism comes from the fact that Phusion Passenger is designed to be friendly to shared hosters which only provide FTP access and no SSH access.

## Installing Phusion Passenger

Visit [the Phusion Passenger download page](https://www.phusionpassenger.com/download#open_source). There are tailor-made, polished installation methods for OS X, Debian/Ubuntu, Heroku, etc. :)

## Getting started

Let's create a Node.js app directory structure:

    mkdir passenger_node_test
    mkdir passenger_node_test/public
    mkdir passenger_node_test/tmp
    cd passenger_node_test
    nano app.js

Enter the following code for app.js:

    var http = require('http');
    var server = http.createServer(function(req, res) {
        res.writeHead(200, { 'Content-Type': 'text/plain' });
        res.end("hello world!\n");
    });
    server.listen(3000);

Now start your application inside Phusion Passenger's Standalone mode:

    $ passenger start
    =============== Phusion Passenger Standalone web server started ===============
    PID file: /Users/phusion/passenger_node_test/passenger.3000.pid
    Log file: /Users/phusion/passenger_node_test/passenger.3000.log
    Environment: development
    Accessible via: http://0.0.0.0:3000/
    
    You can stop Phusion Passenger Standalone by pressing Ctrl-C.
    Problems? Check http://www.modrails.com/documentation/Users%20guide%20Standalone.html#troubleshooting
    ===============================================================================

Open another terminal, and make a request to your app:

    $ curl http://rack.test:3000/
    hello world!

**What just happened?**

 * You created a Node.js application directory structure in the format Phusion Passenger expects it.
 * `app.js` is the entry point to your application.
 * Instead of running `node app.js`, you ran `passenger start`. This command starts Phusion Passenger in its Standalone mode. The Standalone mode does not require Nginx or Apache.

There is also some magic involved with regard to port binding. Normally, a Node.js app listens on a certain port. But when run in Phusion Passenger, this control is inversed: the user tells Phusion Passenger which port to listen on. Phusion Passenger makes the Node.js app listen on some port, and forwards requests to the app. This allows load balancing between multiple Node.js processes.

This works by hooking into the first `http.Server` object in your app that calls `listen()`. That http.Server object will be selected as the server object to receive requests.

When run in Phusion Passenger, the port number that you pass to `listen()` is irrelevant and has no effect. Instead of 3000 we could just as easily have written 4000. The fact that Phusion Passenger Standalone runs on port 3000 by default is not related to what you pass you `listen()`.

## Deploying on Nginx or Apache

Phusion Passenger is an Nginx or Apache module, so it is automatically started along with the web server. Deploying an app is a matter of adding a virtual host entry in your web server, and telling the web server that it's a Phusion Passenger-served app.

Note that the document root must point to the **public** directory of the app! Suppose the app is located in `/webapps/foo`, then:

Apache:

    <VirtualHost *:80>
        ServerName www.foo.com
        DocumentRoot /webapps/foo/public
    </VirtualHost>

Nginx:

    server {
        server_name www.foo.com;
        root /webapps/foo/public;
        passenger_enabled on;
    }

If you visit http://www.foo.com/ now (assuming that your system's DNS or /etc/hosts is configured to route to the web server in question), the request will be handled by your Node.js application.

There are many configuration options that you can tweak. For example you can set the number of processes you want, you can set a memory limit, etc. Please refer to the Phusion Passenger manuals: [Apache](http://www.modrails.com/documentation/Users%20guide%20Apache.html), [Nginx](http://www.modrails.com/documentation/Users%20guide%20Nginx.html).

## Application API

**!! UPDATE October 23 2013: since version 4.0.21, it is no longer necessary to utilize the Phusion Passenger API. Almost all apps that utilize the Node.js http.Server API will work out-of-the-box, and that includes almost all Connect, Express and Socket.io apps. The application file has also been renamed from "passenger_node.js" to "app.js" in order to better follow community conventions. We will update the documentation soon.**

Node.js applications must utilize the Phusion Passenger API. Normally in a Node.js app, the application creates a server socket on a specific port. In Phusion Passenger this control is inverted: Phusion Passenger creates a server socket, and the application should receive requests from that socket. Here's an example of a `passenger_node.js`:

```
PhusionPassenger.on('request', function(headers, socket) {
    var data =
        "Status: 200\r\n" +
        "Content-Type: text/html\r\n" +
        "\r\n" +
        "<h1>Hello Node.js in Passenger</h1>\n";
    for (var i = 0; i < headers.keys.length; i++) {
        var key = headers.keys[i];
        data += key + " = " + headers[key] + "<br>\n";
    }
    socket.write(new Buffer(data));
    socket.destroySoon();
});
```

The object `PhusionPassenger`, which exists in the GLOBAL module and thus is available anywhere, is an EventEmitter which emits `request` events.

An event comes with a `headers` argument which contains the request headers. **Request headers are in CGI format!** For example, an HTTP request like this:

    GET / HTTP/1.1
    Host: www.foo.com
    X-Foo: bar

results in CGI headers like this:

    {
        "REQUEST_METHOD": "GET",
        "HTTP_HOST": "www.foo.com",
        "HTTP_X_FOO": "bar",
        ...
    }

You are supposed to write a normal HTTP response to the socket, and to close it when you are done. The HTTP response may or may not include a status line; Phusion Passenger does not care as long as you provide a `Status` header.

### Don't mess with stdout or stderr

Phusion Passenger uses stdout and stderr to communicate with the application. It is safe for you to log messages to stdout and stderr, but don't do things like redirecting them to a file. Doing so will make Phusion Passenger think your app froze during startup, because it never receives a message back.

## Management

The `passenger-status` tool allows you to inspect Phusion Passenger and the currently application's state, such as what processes exist, how much memory and CPU they use, how many requests they've processed, etc.

The `passenger-memory-stats` tool allows you to inspect the memory usage of all processes related to Phusion Passenger, including the web server, Phusion Passenger itself and the applications. The difference with passenger-status is:

 * passenger-status does not display the web server's memory usage.
 * passenger-status does not display the memory usage of internal Phusion Passenger processes.
 * The metrics displayed by passenger-status are gathered by internal Phusion Passenger processes that run in the background. passenger-memory-stats displays information by querying `ps`. If the Phusion Passenger internal processes are malfunctioning, then passenger-memory-stats still works.

## Troubleshooting

If something doesn't work properly then the first place to look at is the global web server error log. This is because Phusion Passenger's stdout and stderr, as well as the stdout/stderr of all spawned applications, are redirected to the error log. You may find the error reason there.

You can find the web server error log as follows:

 * On Apache, this is the file that is configured in the global (**not** per-vhost) `ErrorLog` directive, and on most systems the default is `/var/log/apache2/error.log`.
 * On Nginx, this is the file that is configured in the global `error_log` directive. The `error_log` directive may also appear in the `http` section, but beware: that one is *not* the global error log. The default filename is `$PREFIX/logs/error.log` on self-compiled Nginx installations, where `$PREFIX` is the prefix on which you configured Nginx. For example, if you configured Nginx with `--prefix=/opt/nginx`, then the default error log location is `/opt/nginx/logs/error.log`. If you installed Nginx with a native package (e.g. through APT or YUM) then the default filename is probably `/var/log/nginx/error.log`.

Do you not see a useful message in the log file? Raise [PassengerLogLevel](http://www.modrails.com/documentation/Users%20guide%20Apache.html#PassengerLogLevel) or [passenger_log_level](http://www.modrails.com/documentation/Users%20guide%20Nginx.html#PassengerLogLevel) to see more verbose messages. If things still don't work, try one of the [support resources](https://www.phusionpassenger.com/support).

## Background

Phusion Passenger began in early 2008 was originally made to serve Ruby web applications. Since then, it has grown to be the most popular application server for Ruby. Unlike most Ruby application servers, both now and then, Phusion Passenger is designed to integrate with the web server, to take as much management work out of the administrator's hands, and generally to be "zero-maintenance".

But from the start, it was designed not to be Ruby-only. It was a little-known fact that Phusion Passenger also supported Python (WSGI) as early as mid-2008. Although we never marketed Python support and although we've always called our Python support "experimental", hosting providers such as Dreamhost were already successfully using it in production for serving Django and other WSGI apps.

In late 2012 we decided to raise Python support to a more official status, namely the beta status. At the same time, Node.js support was introduced. At the time of writing, we expect to be able to give Python a "fully supported" status at the next release (4.0.6). We're also moving forward with better and better Node.js support.

## Your feedback is valuable!

We'd like to hear from you if you're using Phusion Passenger to host Node.js apps! If there are any problems, or even if there are no problems, we'd like to know. Please send an email to [the community discussion forum](http://groups.google.com/group/phusion-passenger). Thank you!