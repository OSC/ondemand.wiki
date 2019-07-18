## Summary

Passenger 6 has a feature for "Generic Language Support", but unfortunately these languages only work when starting processes on TCP ports. This presents an authenticastion issue that is currently avoided by starting all per user web processes on unix domain sockets. One expensive solution would be to add support to Passenger for starting GLS processes listening on unix sockets https://github.com/phusion/passenger/issues/2207. Another solution would be to utlize network namespaces. If each PUN were in a separate network namespace we could prevent unauthorized access to per-user GLS web processes.

There is interest in supporting whitelisting of directories users can access using OnDemand. Currently these optional restrictions are enforced by each app, which is a brittle solution. Using mount namespaces would be a more reliable solution and would remove the responsibility from the apps for implementing these restrictions.

## Requirements

1. Enable Passenger GLS per-user processes to start and prevent unauthorized users from accessing them
2. Enforce optional restrictions (specified by the admin in a configuration file) on what directories users can work with through OnDemand web procesess

## Design

TODO

## Alternative solution

Explore adding support to Passenger for starting GLS processes listening on unix sockets https://github.com/phusion/passenger/issues/2207. This would not address the whitelisting directories. Phusion posted https://blog.phusion.nl/2018/11/06/how-passenger-6-generic-language-support-is-implemented/ that shows how GLS is implemented in an hour code review. So perhaps it would provide a roadmap for adding support for Unix domain sockets.