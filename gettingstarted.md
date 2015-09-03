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

In coach, each node describes a scalable or named set of docker containers based off of a single image, and using nearly-identical docker settings.

Each node has it's own YAML map in the nodes.yml file.

## There are four types of nodes:

1. build: only used to build an image that might be shared across other nodes;
2. volume: only provides volumes which other nodes might use (standard docker practice);
3. service: a full docker container that is expected to run in the background;
4. command: a full docker container that is expected to run in the foreground and terminate.

## Node settings

A typical node settings in the nodes.yml file looks like this:

		# Source volume container
		source:
			Type: volume
			Build: /docker/source

			Host:
				Binds:
					- app/www:/app/www          # host based webroots folder (needs /active subroot for nginx conf)
					- app/source:/app/source    # host based source, as www may softlink into it during dev

		# Database service
		db:
			Type: service
			Build: /docker/db          # DB has a docker build so that we can create databases and set custom passwords.

			Config:
				RestartPolicy: on-failure
				OpenStdin: true

				ExposedPorts:
					3306/tcp: {}

			Host:
				VolumesFrom:
					- files                     # I am not sure if this is needed

## Tokens and secrets