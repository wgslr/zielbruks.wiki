Log and commentary of server setup process performed on a DigitalOcean droplet named `zielbruks2>`.

#### setup unprivileged user
  ```bash
  root@zielbruks2> adduser zielbruks
  root@zielbruks2> passwd -d zielbruks
  root@zielbruks2> cd /home/zielbruks/
  root@zielbruks2> cp -a ~/.ssh ./
  root@zielbruks2> chown -R zielbruks:zielbruks .ssh
  ```

#### install software
  ```bash
  root@zielbruks2> apt update
  root@zielbruks2> apt install python3-pip python3-dev nginx curl
  ```

#### update pip
  ```bash
  root@zielbruks2> pip3 install --upgrade pip 
  ```
  It seems that running the command above broke `pip3` command and made `pip` use python3.
#### install virtualenv
  ```bash
  root@zielbruks2> pip install virtualenv
  ```

#### import ssh keys with access to github repo

  This key was created specifically for thie purpose and is not used elsewhere. Its public key was configured on GitHub as "deployment key" for the zielbruks repository.
  ```bash
  # command run on private computer
  user@local> rsync id_rsa id_rsa.pub zielbruks:.ssh -ia
  ```

#### create virtualenv 
```bash
zielbruks@zielbruks2> mkdir ~/venv
zielbruks@zielbruks2> cd ~/venv
zielbruks@zielbruks2> virtualenv production
```

#### obtain code
```bash
zielbruks@zielbruks2> mkdir ~/production ~/staging
zielbruks@zielbruks2> cd ~/production
zielbruks@zielbruks2> git clone 'git@github.com:wgslr/zielbruks.git'
zielbruks@zielbruks2> cd ~/production/zielbruks
zielbruks@zielbruks2> git checkout master
```

note that `settings.py` must allow correct server hostnames, in particual `localhost`.

#### install dependencies
```bash
zielbruks@zielbruks2> cd ~/production/zielbruks
zielbruks@zielbruks2> source ~/venv/production/bin/activate
(production) zielbruks@zielbruks2> pip install -r requirements.txt
```

#### install wsgi
we choose [gunicorn](https://gunicorn.org/)
```bash
(production) zielbruks@zielbruks2> pip install gunicorn
```

#### prepare database
```bash
(production) zielbruks@zielbruks2> cd ~/production/zielbruks
(production) zielbruks@zielbruks2> ./manage.py migrate
```

#### (optional) ensure application is served
```bash
(production) zielbruks@zielbruks2> cd ~/production/zielbruks
(production) zielbruks@zielbruks2> gunicorn --bind 0.0.0.0:8000 zielbruks.wsgi
# in separate terminal, as the gunicorn is running in the first one:
zielbruks@zielbruks2> curl localhost:8000
```

```bash
root@zielbruks2> vim /etc/systemd/system/gunicorn-production.socket
```
(see `/server-config` in the repository for the file contents)

#### Define service
```bash
root@zielbruks2> vim /etc/systemd/system/gunicorn-production.service
```

#### Enable the socket
```bash
root@zielbruks2> systemctl enable --now gunicorn-production.socket
```

#### verify socket works
```bash
root@zielbruks2> curl --unix-socket /run/gunicorn-production.sock localhost
```

#### configure nginx
```bash
root@zielbruks2> vim /etc/nginx/sites-available/zielbruks-production
root@zielbruks2> cd /etc/nginx/sites-enabled
root@zielbruks2:/etc/nginx/sites-enabled> ln -s ../sites-available/zielbruks-production
root@zielbruks2> systemctl restart nginx
```

Connecting to http://178.128.195.249/ now shows django error: Invalid HTTP_HOST header: '178.128.195.249'. You may need to add '178.128.195.249' to ALLOWED_HOSTS.  
This contradicts the tutorial saying that `localhost` is needed in ALLOWED_HOSTS because of the proxying.

This is solved by not including the default `proxy_params` file or editing it to remove line `proxy_set_header Host $http_host;`


#### to restart gunicorn as unprivileged user:
This command can be run by the user owning gunicorn processes to trigger they restart (i.e. to pick up change in django application declaration)
```bash
zielbruks@zielbruks2> pkill -1 gunicorn -e
```


## Configure staging subsite

Repeat most of the steps above, that is:

1. create `staging` virtualenv in `~/venv`
2. clone the repo into `~/staging/zielbruks` and checkout correct branch
3. install deps from `requirements.txt` in the virtualenv
4. install gunicorn in the virtualenv
5. create socket and service files
6. create nginx config file
7. `systemctl enable --now gunicorn-staging.socket`
8. `systemctl restart nginx`

## Configure automatic deployment
1. create script `update.sh` for fetching newest head of current branch and reloading the server

### Triggering update
The update will be triggered by an ssh request from script running on travis-ci. It will be authenticated with a private key whose public counterpart will be configured on the server to allow only one operation: updating the project. This increases safety since the private key will be known to travis.

This is configured in the `/home/zielbruks/.ssh/authorized_keys` file.

To retrieve the private file during deployment script execution (on travis) we will use encryption as described [here](https://docs.travis-ci.com/user/encryption-keys/).

Encrypting it as an env variable failed:
```bash
$ travis encrypt --pro DEPLOYMENT_PRIVATE_KEY="$(cat ../secrets/deployment-push)"
Detected repository as wgslr/zielbruks, is this correct? |yes| yes
data too large - consider using travis encrypt-file or travis env set
```

Follow the advice - use file encryption:
```bash
travis encrypt-file --pro ../../secrets/deployment-push --add
```

## Sources
* <https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04>#### Create socket for gunicorn