Unicorn and Phusion Passenger are both application servers that support Ruby. Although they share similar basic features, there are large differences in how they approach usage, and large differences in technical decisions and trade-offs.

## Ease of use

Phusion Passenger takes a more holistic approach, and is more like a total, seamless and integrated solution. It requires less system administration knowledge, is easier to setup and requires less human management.

Unicorn acts more like a specialized component that you have to integrate in a larger system. Using Unicorn requires more system administration knowledge and skills.

## Scalability

Both Unicorn and Phusion Passenger can be scaled easily, through the use of HTTP load balancing tools and reverse proxies such as HAProxy and Nginx. Both of them support both inter-server scalability (scaling to multiple servers) as well as intra-server scalability (scaling within a server, on the process level). Both support spawning arbitrary number of processes to support concurrency scenarios.

## Concurrency

## Concurrency

Both Unicorn, as well as the open source variant of Phusion Passenger, are multi-process single-threaded. The Enterprise variant can be configured to be either single-threaded or multithreaded.

Multithreading allows less memory usage and provides higher concurrency than multi-process single-threading. Multithreading is especially suitable for applications that require high I/O concurrency, e.g. applications that perform a lot of HTTP API calls or otherwise block on I/O, or applications which serve WebSockets.

Phusion Passenger Enterprise can be hybrid multi-process multi-threaded. That is, running multiple multithreaded processes. Hybrid mode allows Ruby and Python, which despite having a Global Interpreter Lock, to fully utilize all CPU cores.[1]

[1] Only the case on MRI, not on JRuby and Rubinius. JRuby and Rubinius fully support multi-core threads in a single process.

## Performance

Performance characteristics depends on the workload, so this should be explained in two parts.

### CPU-bound, fast requests

For CPU-bound, fast requests that don't involve blocking I/O, Unicorn and Phusion Passenger (both the open source and Enterprise variant) perform similarly in production, but differently in microbenchmarks. In microbenchmarks Unicorn is faster because in Phusion Passenger, all data goes through an additional process, the PassengerHelperAgent, which sanitizes request headers, coordinates process spawning, collects statistics, etc. The overhead is not big, approximately a little more than an extra `read()`/`write()` call to the kernel. The difference is almost unnoticable when benchmarking over the network. But in local machine microbenchmarks where you are benchmarking how quickly the app can do nothing, Phusion Passenger will appear to be twice as slow because of the extra proxy layer. On the other hand, that extra proxy layer is what allows us to provide accurate statistics and to implement robust process coordination, so it's not there for nothing. We do have some ideas on how to address even this in the future.

### I/O-bound, slow requests

For slow requests that are bound by blocking I/O, Unicorn and the open source version of Phusion Passenger perform similarly, thanks to their identical I/O concurrency models.

Phusion Passenger Enterprise achieves higher concurrency than both Unicorn and the open source version of Phusion Passenger, thanks to support for multithreading.

Note that concurrency is not the same as performance. Because of the limited amount of concurrency provided by the multi-process model, Unicorn and Phusion Passenger (open source) cannot achieve a high throughput for these kinds of workloads because it will spend a lot of time waiting for the kernel to give it more data. While waiting, it does not use CPU, so your system is being underutilized. You can offset this by spawning more processes, but that requires quite some memory.

## Security

Phusion Passenger has a builtin security sandboxing feature. Sandboxing allows one to run different applications in different sandboxes, so that if one application has a security vulnerability, its damage has a lower chance of spreading to other applications on the same system. This implemented by using operating system user account privilege separation features.

Unicorn does not provide any builtin sandbox features. It is possible to run Unicorn in a sandbox, but that is something the system administrator has to manually setup.

Unicorn also lacks certain I/O safety features. In particular, Unicorn cannot be safely exposed to "slow clients", and must therefore be installed behind a buffering reverse proxy, e.g. Nginx. [This is by design](http://unicorn.bogomips.org/PHILOSOPHY.html), which is why Unicorn is only ever used together with Nginx, and cannot be directly exposed to the Internet by itself. It is a sound design decision, and when setup correctly, I/O safety is excellent. However it does mean that it requires more setup on part of the system administrator.

Phusion Passenger has I/O safety features built in, and does not require extra integration with a buffering reverse proxy. Phusion Passenger in its Standalone mode can also be directly exposed to the Internet, so that it can be used with minimal setup time.

## Multitenancy

Phusion Passenger is designed for multitenant (multi-app) deployment by default. This shows in both usage and the management tools. With a single Phusion Passenger install, you can easily deploy multiple apps. With a single set of management tools, you can manage *all* your apps.

With Unicorn, you have to manage each app individually.

## Management tools

Unicorn provides some management tools which allow you to stop or restart Unicorn and to query its status. The tooling is minimalistic, and provides limited information, though the information that is available is very useful.

Phusion Passenger provides management tools that provide much more insight. Phusion Passenger allows you to stop, restart and to query its status through command line tools like `passenger-status`, `passenger-config`, `passenger-memory-stats`. These tools are regular command line tools, and their access can be controlled through `sudo`, which is a very Unix way of doing things.  These tools display everything Unicorn's tools display, plus the exact requests that are currently running, how long they've been running, the application's CPU and memory usage, etc.

## Debugging and inspection

The open source version provides tools for debugging stuck applications by displaying all threads' backtraces, while Unicorn does not appear to have such functionality. Phusion Passenger Enterprise provides a live IRB console that you can attach to any live, running process for inspection. It also provides ruby-debug integration that you can use even in multi-process mode. In Unicorn, the debugger is only available in non-clustered mode.

## Documentation

Unicorn's documentation consists of a number of short documents on [the Unicorn website](http://unicorn.bogomips.org/index.html). Its documentation is short, clear and concise. For the most part, the Unicorn documentation assumes that the user is already familiar with the Apache or Nginx, and provides no further documentation on the usage of the web server. The documentation requires deep system administration knowledge to understand.

Phusion Passenger provides an extensive Users Guide ([Apache version](http://www.modrails.com/documentation/Users%20guide%20Apache.html), [Nginx version](http://www.modrails.com/documentation/Users%20guide%20Nginx.html)). It documents installation, uninstallation, cryptographic verification, basic usage, deployment, management and troubleshooting in detail, with OS-specific information and instructions. There exist appendices and documents which describe the internals in detail, e.g. the [Architectural Overview](http://www.modrails.com/documentation/Architectural%20overview.html) and the appendix which describes [the workings of the Smart Spawning Method](http://www.modrails.com/documentation/Users%20guide%20Nginx.html#spawning_methods_explained). There is also a detailed reference for all possible Phusion Passenger configuration options. The documentation tries to appeal to both novices (those who are neither familiar with Apache/Nginx, nor with Ruby, or even Unix system administration) as well as advanced users. This is, for example, shown in the [About environment variables](http://www.modrails.com/documentation/Users%20guide%20Nginx.html#about_environment_variables) appendix.

Incidentally, the Phusion Passenger documentation for the Smart Spawning Method also documents caveats that one should be aware of when using preload_app in Unicorn, for which minimal documentation exists. This is because both mechanisms are similar.

## Language and runtime support

Phusion Passenger is a polyglot, multi-application server. It supports [Python](http://www.modrails.com/documentation/Users%20guide%20Apache.html#_deploying_a_wsgi_python_application), [[Node.js|Phusion Passenger: Node.js tutorial]] and [[Meteor|Phusion Passenger: Meteor tutorial]]. Unicorn is Ruby-only.

Unicorn does not support JRuby and Rubinius, while Phusion Passenger does.

Neither Unicorn nor Phusion Passenger support Windows. Both of them require a Unix OS.