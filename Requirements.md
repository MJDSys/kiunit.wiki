These are only the base requirements.  Eventually they will be expanded with more features as needed.

Functional
----------
1. All running apps + support files lives in an immutable, versioned location.  Writable locations are fine to have available, but are not directly deployed.
2. All running apps have an easy to identify way to start.
3. All applications running state is tracked, to ensure that they remain running.
4. When an application is not running, and is not explicitly marked to not be running, it should be started.  It is appropriate to back off this startup for automatic requests to avoid overload.
5. Applications should be free to do what is necessary to manage themselves.  Due to POSIX limitations, some actions may be prohibted regarding process management.  This is in scope, as more sophisticated methods would start competiting with systemd.
6. All running apps should not be able to trivially interact with each other except through authorized communication channels.  Inadvertent leaks are included.
7. Service configuration can be centrally managed.  Applications should be able to easily read this configuration, but unable to permentantly change it.
8. Configuration is separately managed from code, and deployed through different mechanisms.
9. Configuration can be easily modified at run-time through a run-time interface.