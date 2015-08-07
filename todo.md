# COACH ToDo List

1. Make an init handler that copies ~/.coach/Templates/{template} into the current folder for "$/> coach init user {template}"
2. Make an init handler that clones a template from a git url
3. Make the Default init operation actually produce a working environment
4. Make the default handler produce an environment that actually works (currently the www site doesn't produce a home page)
5. Add some default init templates from other contributers (accepting PRs now)
6. Add a help operation, and append the operation interface to include a help() method
7. Make command nodes "single" by default, and only remove the container if they are "temporary"
8. Add a new node type "dynamic" that allows named scaling