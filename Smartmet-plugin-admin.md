# Introduction

Smartmet plugin admin provides status and administration services.

The admin plugin queries described in this section should not be
directly accessed by users. Since the front ends delegate the requests
to a random background machine, the plugin is usually called for a
dedicated machine as given in the example below. In the queries m1 and
m2 are machine for which the information is sought.

<pre><code>
http://data.fmi.fi/m1/admin?what=<task>
http://data.fmi.fi/m2/admin?what=<task>

</code></pre>

The admin plugin  provides adminstartion  information about the server state such as:
 
* Cluster information
* Known backends and service access information
* Available qengine data
* geoengine cache status
* geoengine reload

## Cluster information
The Cluster status information can be requested both from the frontends and the backends. However, one cannot choose the frontend, since the selection is done by the load balancer.

The following are some example queries:
* The query to get the broadcast cluster status information at the frontend
<pre><code>
 http://data.fmi.fi/admin?what=clusterinfo
<\code></pre>

The result of this query consists of the server information and the services known by the frontend server.

<pre><code>
<b> Broadcast Cluster Information </b>
This server is a FRONTEND 
* Host: hostname
*Comment: Smartment server in "hostname"
* HTTP interface: Host IP:port
* Throttle Limit: 0
* Broadcast Interface: Broadcast IP address

<b> Services known by the frontend server </b>
* URI's of different different services and plugins
</code></pre>

* The query to get the backend status information for backend server  bs1
<pre><code>
 http://data.fmi.fi/bs1/admin?what=clusterinfo
</code></pre>

The result of this query consists of the server information and the services currently provided by this backend server
<pre><code>
<b> Broadcast Cluster Information </b>
This server is a BACKEND
* Host: hostname
* Comment: Smartment server backend
* HTTP interface: Host IP:port
* Throttle Limit: 0
* Broadcast Interface: Broadcast IP address

<b> Services currently provided by this backend server
    /
    /admin
    /autocomplete
    /avi
    /csection
    /dali
    /download
    /favicon.ico
    /flashplugin
    /meta
    /observe
    /pointforecast
    /salami
    /textgen
    /timeseries
    /trajectory
    /wfs
    /wfs/eng
    /wfs/fin
    /wms
</code></pre>

Note that the first request for cluster status is not handled by the admin plugin, since the admin plugins are installed only in backend machines. The request is handled by the frontend plugin.