KiUnit's primary purpose is to handle PaaS work, while keeping dependencies and configuration minimized.  Configuration should remain as simple as possible, to keep all upgrade paths as simple as possible.

Note that this minimalization will require not supporting various features that more complete solutions offer.  However, KiUnit is meant to work were such solutions wouldn't.

Planned components
------------------

1. Simple Git push to deploy new version.

 To keep deployment as simple and trackable as possible, deployment will be in the form of a git repository.  The git repository should contain the entire system ready to go (not further steps are necessary for build/deployment).  [[Repository Layout|RepositoryLayout]].  Upon detecting a git push, the system will update any necessary pieces (for now executing some database update script), and then restarting the service.  A restart will not appear different then a startup (for now).
 
 For simplicity, KiUnit will not be self-hosting.  While it would be nice to update KiUnit by pushing to a Git repository, reality dicates this would require to much special casing to be handled now.
2. Managing various resources from easy to use web interface (or the like).  Ideally this would be in the form of simple variables (eg. DB_CONNECT_STRING)

 To help manage each application, KiUnit will provide a way to pass configuration items down.  Primarily this is for databases, like in the given example.  For now this will remain relatively simple.
3. Automated process restart upon crashes.

 A simplistic process monitor will ensure the application remains running.  This support is not meant to be fool proof, like systemd.  However, systemd requires far more out of the system to function correctly.
4. Process separation through unix user/groups.

 To prevent direct contamination between applications, each will run as a different user.  Note that this isn't fool proof, nor fully isolation each application.  However, for simple applications for hobbyists and the like this should be sufficient.  More complicated separation would (again) require further support from the system, and allow other more complete solutions to be used.