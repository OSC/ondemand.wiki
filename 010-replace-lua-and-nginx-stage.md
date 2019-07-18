## Summary

Alternative solution to 007-ihpc-authentication-abstraction-with-ssl (moving the proxy to the PUN) and 009-remove-ood-portal-generator.md. We would replace lua and nginx stage with a another proxy that can be extended to map users and manage PUN processes.

Benefits:

1. simplify the architecture
2. shift complexity from Apache to this new process
3. optionally utilize this new tool's support for authentication OR add a place for two factor authentication to be integrated

## Requirements

- replicate the functionality currently provided by lua and nginx_stage: PUN process management, PUN config generation, user mapping, and possibly /rnode and /node proxies to interactive apps

## Design

Ideas:

- See Consul as a possibility [[007-ihpc-authentication-abstraction-with-ssl]]
- Write our own from scratch