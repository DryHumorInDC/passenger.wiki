When using the [Phusion Passenger Enterprise](https://www.phusionpassenger.com/enterprise) cloud license, you are billed per server per hour. There is a mechanism which automatically reports usage to the Phusion licensing server. This is implemented by sending a certain HTTPS request to the Phusion Passenger website, https://www.phusionpassenger.com, every 15 minutes, on every server that Phusion Passenger Enterprise is running with a cloud license.

Sometimes, this manner of reporting usage data is not desirable, e.g. because of organizational security policies. For example, the servers that run Phusion Passenger Enterprise might block all outgoing traffic, or the network intrusion detection system might flag the usage reports as suspicious. To address these concerns, Phusion Passenger Enterprise provides the ability to report usage through periodic batch jobs.

## Conceptual overview

The setup works as follows:

 1. Phusion Passenger Enterprise stores usage data on the local disk, but does not send them to the Phusion licensing server.
 2. On each server that runs Phusion Passenger Enterprise, a batch job A generates a package from the usage data that's stored on disk.
 3. All these packages are copied to another machine ("Charlie"), e.g. through SCP, USB stick, etc.
 4. On machine "Charlie", a batch job B uploads all these packages to the Phusion licensing server.
