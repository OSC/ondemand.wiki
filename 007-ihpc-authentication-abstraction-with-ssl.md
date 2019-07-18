## Summary

Terms

1. Service discovery - https://www.nginx.com/blog/service-discovery-in-a-microservices-architecture/
    a. Client side discovery is where the client queries a service registry (database) to get a list of available service instances. The network location of a service instance is registered with the service registry when it starts up. It is removed from the service registry when the instance terminates.
    b. Server side discovery: client queries load balancer which queries service registry
2. Service registry - a database of network locations of available service instances
3. Zero-trust networking - inside the network, both a client and a server must authenticate each other
4. Mutual TLS
		a. Example of how this is done in Consul shows the kinde of things involved: https://learn.hashicorp.com/consul/security-networking/certificates
5. Edge proxy - sits at the "logical extreme or edge" of the network - the Apache proxy code in OnDemand might be closest to this
6. Sidecar proxy - deployed along with an app; the sidecar is responsible for external network communications with the app. In OnDemand, an example of a Sidecar is the use of an NGINX proxy to proxy to a Shiny app, both running in a batch job on quick-batch. Also on the web node in OnDemand, the per user NGINX is a kind of sidecar proxy to the various apps managed by Passenger. ![https://miro.medium.com/max/500/1*eArKroKLGiZJVFEnTzwXVw.png] from https://blog.envoyproxy.io/service-mesh-data-plane-vs-control-plane-2774e720f7fc
6. Data plane - the sidecars their apps and the sidecars perform tasks (service discovery, health checking, routing, load balancing, authentication and authorization, observabiilty). If we all traffic route from Apache to the PUN, then PUN plus sidecar proxies with interactive apps might a simple service mesh data plan
7. Control plane - policy and configuration for running data plans; doesn't touch requests; example in OnDemand is the batch job that starts the interactive app, or writes network connection information to the service discovery database; also the Apache Lua modules and Ruby `nginx_stage` script act as a type of control plane
8. Service Mesh - Control plane + Data plan


## Requirements

1. Encrypt communication between proxy and interactive apps
2. Authenticate communication between proxy and interactive apps in a standard way, removing the burden of authentication from the interactive app itself and removing the need to pass credentials to the user's web browser
3. Per user SSL certificate means some type of automated certificate provisioning is required

## Design

Ideas include:

- shift the rnode and node proxies from Apache to the PUN; might make it easier to add per user SSL between PUN and interactive apps and would reduce Apache configuration complexity, but may increase latency
- instead, keep the rnode and node proxies with Apache, but figure out how to dynamically use a per-user certificate for secure communication with the interactive app
- keep rnode and node proxies in Apache and add SSL
- use a Mutual TLS solution i.e. Two-way authentication between PUN and interactive apps
- add a side car alongside each interactive app, and proxy to interactive apps using IPC

Candidates for interactive app sidecars to explore:

- NGINX
- Envoy
- socat
- websockify (maybe for VNC apps we can add authentication)


Candidates for certificate management to explore:

- ???

Other explorations:

- Consul is an easy install (single binary)
  - > Consul has a client-server architecture and is the “control plane” for the service mesh. Multiple servers are deployed for high availability, and a pool of clients run on every host. Clients integrate with sidecar proxies, such as Envoy, that provide the “data plane” for the service mesh.
  - [! https://www.datocms-assets.com/2885/1559591755-control-and-data-plan-diagramexpanded.svg]

See [[006-persistence]] for how we could handle a service discovery mechanism. Basically, we would be looking for an alternative to a yaml config file written to an NFS mount for the batch jobs to write the connection information.

## Drawbacks

1. This solution could eliminate the feature of sharing a view only Desktop session link with other users.
2. Sidecars will likely require new installation on compute nodes. Note [websockify](https://github.com/novnc/websockify) is a type of sidecar that we required to install for OnDemand to work and that has not be a problematic for sites to install.
3. Latency will be introduced by using SSL and possibly modifications to how we proxy requests.