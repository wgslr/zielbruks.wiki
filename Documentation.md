# Installation

## Requirements

- python3 dependencies listed in `requirements.txt` - can installed via pip3
- a webserver, e.g. `nginx`
- a [WSGI](https://wsgi.readthedocs.io/en/latest/what.html) server (for webserver-python communication) - this app has been tested with [Gunicorn](https://gunicorn.org/)
- `redis` and `rabbitmq` systems for periodic e-mail notifications

Detailed account of installation of those requirements as well as configuring the app can be found at [the project wiki](https://github.com/wgslr/zielbruks/wiki/Deployment)

## Configuration

App configuration is read from files in `zielbruks/settings/` directory. Common settings are set in `base.py` and overriden by environment-dependent file.
Which file is read depends on `zielbruksenv` environment variable set to `production` or `development`. The default is `production` leading to use of `zielbruks/settings/production.py`.

The variables to set in the settings file are:
- `SECRET_KEY` - must be a long, random alphanumeric string
- `EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` - credentials used for sending notification emails 
- any other settings that need to be changed from the default 


### User account
Access to the application requires signing in as a user. To create one, use `manage.py` utility:
```bash
./manage.py createsuperuser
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
| ---| ---| ---| ---| ---| ---| ---| 
| YYY-MM-DD | HH:MM | HH:MM | _string_ | name surname | _string_ | _string_ |


Required format of students list import:
| Index number | Name | Group |
| ---| ---| --- |
| _number_ | name surname | _string_ |


