FieldHub may serve as a central synchronisation server for different projects using [Field Desktop](../desktop) clients.

In general there are two aspects to syncing Field data:
1. Image data
2. Database data

Image data is saved as files directly in filesystem, while everything else resides in a [CouchDB](https://couchdb.apache.org/) (FieldHub) or [PouchDB](https://pouchdb.com/) (Field Desktop). FieldHub serves as a simple reverse proxy to a CouchDB installation, because CouchDB and PouchDB are able to sync database states out of the box (see its official [documentation](https://docs.couchdb.org/en/stable/replication/index.html)). Besides this reverse proxy, the FieldHub application implements the image file syncing logic.

If you are already running your own CouchDB, you can install FieldHub alongside by setting its environment variables accordingly (see below). Each project creates its own database within CouchDB.

# Installation

## Recommended server specification

FieldHub is not that resource hungry when it comes to CPU and RAM usage. Your main concern should probably be the available hard drive space: Projects may produce a lot of high resolution images, so plan accordingly.

## Prerequisites

* [Docker](https://www.docker.com/)
* CouchDB installation

## Deployment

The Docker images are currently hosted in the Github Container Registry: https://github.com/dainst/idai-field/pkgs/container/field_hub.

**Environment variables**
* HOST, the host domain you will run the application from, for example "server.field.idai.world".
* SECRET_KEY_BASE, 64 character random string, see https://hexdocs.pm/phoenix/deployment.html#handling-of-your-application-secrets.
* COUCHDB_URL, base url to your CouchDB installation, for example "http://example.com:5984".
* COUCHDB_ADMIN_NAME, admin username for the CouchDB.
* COUCHDB_ADMIN_PASSWORD, admin password for the CouchDB.
* COUCHDB_USER_NAME, application user name used by FieldHub. The user will be created if you run the setup command.
* COUCHDB_USER_PASSWORD, application user password used by FieldHub.

**Volumes**

The FieldHub application will save synced images at `/files` within the Docker container. If you want to make the images persistent, you should therefore mount a host volume accordingly and make sure the container user has read/write access.

See also the [deployment example](https://github.com/dainst/idai-field/tree/master/server/deployment_example).

## First steps

_(If you have an existing project in your Field Client, you also have to create an empty project with the same name as described below. When you first sync your Field Client to the server, the server database and images will get updated to the Field Client project state.)_

- First you should run the setup [CLI](#manual) command `setup()`.
- Create one or more projects. It is expected that each project and its user have the same name. The easiest way to create an empty project is running one of the `create_project(..)` commands. This will achieve 4 things:
  - Create an empty database with the given name
  - Create a user with the same name and a password
  - Add the user as a member of the newly created database
  - Create the image file directories in the filesystem

Afterwards you should be able to use the credentials to sync your Field Client with the server.

# Manual

The [FieldHub.CLI](https://github.com/dainst/idai-field/blob/field_hub-3.2.0/server/lib/field_hub/cli.ex) module implements a range of CLI functions.

## General usage

To call the CLI functions (from within your FieldHub docker container) use the pattern:

```
/app/bin/field_hub eval 'FieldHub.CLI.<function_name>("<string parameter>")'.
```

For example add a new project by running:

```
/app/bin/field_hub eval 'FieldHub.CLI.create_project("my_project", "very_secret_password")'
```

## Core commands

`FieldHub.CLI.setup()`

Runs the basic setup that will
- Initialize the CouchDB in single node mode (if not already initialized).
- Create the application internal user (if not already present).
- Set the application user as a member to all (non-system) databases in the CouchDB.

`FieldHub.CLI.create_project("<project_name>", "<user_password>")`

Creates a project with name `<project_name>`, adds a user with name `<project_name>` and password `<user_password>`.

`FieldHub.CLI.create_project("<project_name>")`

Creates a project with name `<project_name>`, adds a user with name `<project_name>` and a random password (make sure to write it down).

`FieldHub.CLI.delete_project("<project_name>")`

Deletes the specified project's database, while currently keeping all files that have been uploaded.

`FieldHub.CLI.get_project_statistics("<project_name>")`

Prints statistics about the given project (number of documents in the database, uploaded files...).

`FieldHub.CLI.get_project_statistics()`

Prints statistics about the _all_ projects (number of documents in the database, uploaded files...)

`FieldHub.CLI.get_project_issues("<project_name>")`

Prints issues with the given project (for example missing original images), that project members should fix before publication.

`FieldHub.CLI.set_password("<user_name>", "<user_password>")`

Sets new password `<user_password>` for user with name `<user_name>`.

# Creating backups

Creating regular backups is recommended.

## Database 

To backup CouchDB, please refer to its official [documentation](https://docs.couchdb.org/en/stable/maintenance/backups.html).

## Image files
As described in the [deployment](#deployment) section, files are stored at `/files` within the Docker container. 

__In general, you should always mount a Docker volume at `/files` to avoid data loss when containers are recreated.__

FieldHub never discards image data: If FieldHub receives a `delete` request while syncing, the original file is kept and FieldHub creates an empty file of the same name with
a tombstone suffix (`<file UUID>.deleted`). Afterwards, FieldHub will treat the file as deleted while syncing.

# Restoring backups

Restoring backups under the same project name is tricky, because as long as one person still uses the old state and is actively syncing with FieldHub, the syncing logic will just fast forward from your restored backup to that person's state. We recommend therefore to restore backups with a new or updated project name. 

1. Database

* If you backed up by copying `.couch` files, copy the backed up `.couch` file into your CouchDB's `data/shards` directory with a new database name: For example `my_project.1234567890.couch` may become `my_project_backup.1234567890.couch`.
* If you backed up using replication, replicate the backup with an updated name like `my_project_backup` into the CouchDB used by FieldHub.

Afterwards open your database in [Fauxton](https://couchdb.apache.org/fauxton-visual-guide/index.html) and search for the project's `Project` document:

```JSON
{
   "selector": {
      "resource.type": "Project"
   }
}
```

Open the document and update the `identifier` field to match the new project name and save the document.

2. Image files

Copy the backed up image files to FieldHub's image directory with the new name: `<path on your host>/files/my_project_backup/`. Make sure FieldHub is able to read/write the copied directory.

3. Recreate user

Run one of the `create_project_with_default_user` CLI functions to recreate a user for project `my_project_backup`. The script will give you feedback that the project already exists, but will create a new user and password anyway. 

4. Inform your Field users

Now you can prompt your Field users to download the project `my_project_backup` with the new credentials.