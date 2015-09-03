# Getting started

## Initializing a new project

The coach init operation can be used to turn an existing project into a coach project.  This command does nothing more than add a .coach folder, with coach settings into the current folder.

The init operation has three modes:
- default: add a default set of configurations to the existing project
- user: copy a settings template from ~/.coach/templates/{template} to the current project
- git: checkout a git project to the current path

### Example usage:

1. Default init
    $/> coach init

## Getting a project up and running

Once a project has been initialized, you should customize the following files to meet your needs:

.coach/conf.yml: general settings for the project
.coach/nodes.yml: A list of nodes used for the project

Once the settings meet your needs, you can get all of your docker containers and images ready using the following sequence of commands:

    $/> coach build
    $/> coach pull
    $/> coach create

At this point, you can start your docker container set using:

    $/> coach start

You can stop the project containers using:

    $/> coach stop

## What to use for nodes


## Tokens and secrets
