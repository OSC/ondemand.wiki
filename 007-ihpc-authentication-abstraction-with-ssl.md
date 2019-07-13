## Summary

TODO

## Requirements

1. Encrypt communication between proxy and interactive apps
2. Authenticate communication between proxy and interactive apps in a standard way, removing the burden of authentication from the interactive app itself
3. Per user SSL certificate means some type of automated certificate provisioning is required

## Design

Ideas include:

- shift the rnode and node proxies from Apache to the PUN; might make it easier to add per user SSL and would reduce Apache configuration complexity, but may increase latency
- keep rnode and node proxies in Apache and add SSL
- use a Mutual TLS solution i.e. Two-way authentication


## Drawbacks

This solution could eliminate the feature of sharing a view only Desktop session link with other users.
