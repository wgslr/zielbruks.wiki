**Table of contents**

- [Installation](#installation)
  - [Requirements](#requirements)
  - [Configuration](#configuration)
  - [Running](#Running)
- [Usage](#Usage)
  - [Importing data](#importing-data)
  - [Viewing and editing schedule](#viewing-and-editing-schedule)
  - [Conflicts](#conflicts)
  - [Batch modification](#batch-modification)
  - [Exporting schedule](#exporting-schedule)
  - [Editing and removing groups, teachers etc.](#editing-and-removing-groups,-teachers-etc)


# Installation

## Requirements

- python3 dependencies listed in `requirements.txt` - can installed via pip3
- a webserver, e.g. `nginx`
- a [WSGI](https://wsgi.readthedocs.io/en/latest/what.html) server (for webserver-python communication) - this app has been tested with [Gunicorn](https://gunicorn.org/)
- `redis` and `rabbitmq` systems for periodic e-mail notifications

Detailed account of installation of those requirements as well as configuring the app can be found at [the project wiki](https://github.com/wgslr/zielbruks/wiki/Deployment).

## Configuration

App configuration is read from files in `zielbruks/settings/` directory. Common settings are set in `base.py` and overriden by environment-dependent file.
Which file is read depends on `zielbruksenv` environment variable set to `production` or `development`. The default is `production` leading to use of `zielbruks/settings/production.py`.

The variables to set in the settings file are:
- `SECRET_KEY` - must be a long, random alphanumeric string
- `EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` - credentials used for sending notification emails 
- any other settings that need to be changed from the default 

You can also use `os.environ[VARNAME]` as the variable value to obtain its value from the environment. The environment variables can be then set in the systemd service files. 


### User account
Access to the application requires signing in as a user. To create one, use `manage.py` utility and follow the interactive instructions:
```bash
$ ./manage.py createsuperuser
Username (leave blank to use 'wojciech'): admin
Email address: admin@domain.com
Password: 
Password (again): 
Superuser created successfully.
```


## Running

Assuming usage of nginx and gunicorn, the application can be managed using systemd service and socket files, examples of which are present in the `server-config` directory. Also sample nginx and gunicorn configuration files are present there.

With all files in place, run `systemctl enable --now gunicorn-production.socket`. Now the app will receive any incoming traffic from nginx.


# Usage

All available functionality can be reached from the top menu:  
![](./images/topmenu.png)

## Importing data

Classes and students data can be imported using the "Upload" pages.

Supported file formats are Microsoft Excel files (`.xlsx`) and comma-separated `.csv` files.

Required format of the schedule upload file:

| Day | Start time | End time | Subject | Professor | Group | Room |
| --- | ---| ---| ---| ---| ---| ---|
| YYY-MM-DD | HH:MM | HH:MM | _string_ | name surname | _string_ | _string_ |


Required format of students list import:

| Index number | Name | Group |
| --- | --- | --- |
| _number_ | name surname | _string_ |


When importing classes schedule, records for all mentioned subjects, teachers, groups and rooms are created. Repeating import of existing data never creates duplicates of classes or other records.


## Viewing and editing schedule

The _Home_ page displays calendar with all scheduled classes. They are color-coded to visually identify same rooms (background color) and same student groups (left bar color).

After selecting an event with a mouse click, detailed description is displayed in the bar above calendar and buttons "Edit event" and "Delete event" appear.

## Conflicts

Below the calendar on the main page is a list of all conflicting classes. The same list can be accessed on the page _Conflicts_.

Each conflict has one of the following types:
- `PROFESSOR` - the same person is to teach two or more classes at the same time
- `ROOM` - two or more classes at a time are scheduled in the same room
- `GROUP` - one student group has more than one class scheduled at the same time

## Batch modification
On the home page, there are checkobex next to each class listed in _Conflicts_ section. They can be used to select events for batch modification. New values for modified fields can be set at the top of the conflicts list. Click _Edit_ or _Delete_ button above the list to apply the change to all selected classes.

## Exporting schedule

Current state of the schedule can be exported in csv and excel format (analogous to the import format) using the _Export schedule_ button on the home page.

## Editing and removing groups, teachers etc.

All such entities can be modified and removed using the _Admin Page_ available in the top-right corner of the page.