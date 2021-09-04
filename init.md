
## Making a new Jove project space

This should be simple.

The original concept was `tbx init` that would create or transform a new directory into a Jove workspace.

Snags:

First off, this means the CLI must be installed globally.   

Trying this, we immediately get a complaint about `webpack` not being available.  

This has left me paralyzed with indecision at this point (and I'm also not really into it right now).   Do we:

1. Try to include `webpack` in the cli package so that it comes along with the global install?
2. Come up with a less elegant non-global scheme?
3. Create an entirely new cli command for purpose of init only?

We could conceive of a Jove Control Center / Dashboard app that includes creation, and also log management, and asset management.  <groan>  thoughts naturally start to go to a visual layout aid.  
The Projectus idea starts to come back, but that's overblown... but... maybe a project lifecycle tracker and documenter that ultimately takes us to the alpha store and then pitches off for release to market stores.  During development phases a project could be open to discovery and collaboration or investment, similar in some ways to Alcaeus.  Maybe this is a future idea.  After Alcaeus.

Back to reality -- Try to get the global option to work.


