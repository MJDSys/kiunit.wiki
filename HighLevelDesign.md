There are a few separate pieces to the whole system to make it work:

1. Master watcher.  Keeps all process started, and reads configuration and ensures current system matches input.  (Configuration reader should be moved out for security?)
2. Individual watchers.  These are separate from the master so that they are always in the correct operating environment.
3. Repository handler.  This deals with the repository management, passing on relevant information to the master as the details change.
4. Configuration manager.  This runs as a separate process that changes the configuration.  It runs separately as it may accept outside untrusted input, and this should preferably not run as root to make exploitation harder.

Master Watcher
--------------
To start, whenever configuration changes, master watcher will effictevely restart, restarting all process as well.  This avoids the harder incremental change approach.  Eventually this fake restart should be removed.  Note the master watcher will not actually quit or exec(3) in this case.  It will if 