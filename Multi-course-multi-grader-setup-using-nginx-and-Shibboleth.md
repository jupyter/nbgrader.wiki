# Kick-off

Sources:
* [jhub_shibboleth_auth](https://github.com/gesiscss/jhub_shibboleth_auth)
* [jhub-shibboleth-user-authenticator](https://libraries.io/pypi/jhub-shibboleth-user-authenticator)
* [Using nbgrader with JupyterHub](https://nbgrader.readthedocs.io/en/stable/configuration/jupyterhub_config.html)

Pre-requisites:
* properly DNS record for the JupyterHub server (replace string FQDN.YOUR.SERV.ER in the followings, accordingly)
* available SSL port (443) - tried to use other ports, too, but no luck (Shibboleth requires 443 or 8443, AFAIK)
* registered Shibboleth SP (if `jhub-shibboleth-user-authenticator` is going to be used)
* SSL certificates, e.g. via Let's Encrypt
* (debian buster) linux distro on server with
* `docker`, `docker-compose` pkgs.

# Setup nginx / shibboleth / JupyterHub

Get docker images:
```
docker image pull gesiscss/nginx-shibboleth
docker image pull jupyterhub/jupyterhub
```
Create directories for docker-compose:
```
mkdir -p /var/lib/docker-jhub/{nginx,jupyterhub}
cd /var/lib/docker-jhub
```

## Nginx and Shibboleth configuration

Get and patch [nginx.conf](https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/CONFIG.rst#configure-nginx)
```
patch nginx/nginx_shibboleth.conf <<EOF
...(!!!TO DO!!!)
EOF
```

Populate `nginx/shibboleth_conf` (it is another story) and edit `shibboleth2.xml`, `attribute-map.xml`, etc.

Get and patch [docker-compose.yaml](https://github.com/gesiscss/jhub_shibboleth_auth/blob/master/docker/shibboleth/example-docker-compose.yaml)
```
patch docker-compose.yaml <<EOF
...(!!!TO DO!!!)
EOF
```

Start containers:
```
docker-compose up -d
# or
#docker-compose up &>>/var/log/jhub-nginx.log &
#tail -f /var/log/jhub-nginx.log
```

## Upgrade packages

Execute commands in jupyterhub container:
```
docker-compose exec jhub bash
apt update
apt upgrade
apt install mc nano less # etc.
chmod o-rx /home # it is worth denying access to list /home
exit
```

## Basic JupyterHub configuration

Generate basic `jupyterhub_config.py`:
```
docker-compose exec jhub bash
jupyterhub --generate-config # though this contains only commented lines...
# (change or) add the following lines to it:
cat >>jupyterhub_config.py <<EOF
c.JupyterHub.ssl_cert = '/etc/letsencrypt/live/FQDN.YOUR.SERV.ER/fullchain.pem'
c.JupyterHub.ssl_key = '/etc/letsencrypt/live/FQDN.YOUR.SERV.ER/privkey.pem'

c.Authenticator.admin_users = {'UID_FROM_SHIBBOLETH_TO_BE_ADMIN'}

c.JupyterHub.authenticator_class = 'jhub_shibboleth_user_authenticator.shibboleth_user_auth.ShibbolethUserAuthenticator
# use a different cookie entry as the user name:
c.Authenticator.header_name = 'ATTRIBUTE_FROM_SHIBBOLETH'

# put some extra values in the auth_state for the spawner
# don't forget to activate c.Authenticator.enable_auth_state = True (??? IS THIS WORKING ???)
c.Authenticator.auth_state_header_names = [
     'Sn', 'Persistent-Id', 'Ou', 'Mail', 'Givenname', 'Eppn', 'Displayname',
     'Affiliation', 'Shib-Session-Id', 'Auth_type', 'Remote_user'
]
EOF
adduser -q --gecos "" --disabled-password UID_FROM_SHIBBOLETH_TO_BE_ADMIN
pip install jhub-shibboleth-user-authenticator==0.1.6
exit
```
If you want to test your setup and login to your freshly configure JupyterHub server, you need to install `notebook`
(which is otherwise installed automatically with `nbgrader`):
```
docker-compose exec jhub pip install notebook
```

Now, restart `jhub` container and you can try to login with Shibboleth authentication. (If not using Shibboleth, the last 10 line can be dropped, and you can use the default PAM authenticator, or an OAUTH2 method...)
```
docker-compose restart jhub
```

# Nbgrader setup

Install `nbgrader` in editable mode (if the source is needed to be patched):
```
docker-compose exec jhub bash
apt install git
cd /usr/local
pip install -e git+https://github.com/jupyter/nbgrader#egg=nbgrader
jupyter-nbextension install nbgrader --system --py --overwrite
jupyter-nbextension enable nbgrader --system --py
jupyter-serverextension enable nbgrader --system --py
```

Disable `formgrader` and `course_list` modules for regular users (students):
```
for m in formgrader course_list; do
    jupyter-nbextension disable $m/main --system --section=tree
    jupyter-serverextension disable nbgrader.server_extensions.$m --system
done
# is this needed? (it is accessible from formgrader only...):
jupyter-nbextension disable create_assignment/main --system
#
mkdir -p /srv/nbgrader/exchange
chmod a+rw /srv/nbgrader/exchange
ln -s /srv/jupyterhub /etc/jupyter
```

Create global `nbgrader_config.py`:
```
cat <<EOF >/etc/jupyter/nbgrader_config.py
from nbgrader.auth import JupyterHubAuthPlugin
c = get_config()
c.Exchange.path_includes_course = True
c.Authenticator.plugin_class = JupyterHubAuthPlugin
EOF
exit # from docker container
```

## Create and setup courses

TO DO:
* modify `jupyterhub_config.py`
* `adduser ...`
* enable/disable nbgrader modules
* setup grader directories
* ...

## Create and setup tutors (instructors)

TO DO:
* `adduser ...`
* enable/disable nbgrader modules
* add tutors to the corresponding formgrade groups of their courses
* chmod directories
* ...

## Create and setup students

TO DO:
* `adduser ...`
* import students to the corresponding nbgrader groups of their courses
* chmod directories
* ...