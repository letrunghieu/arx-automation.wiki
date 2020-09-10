# Post installation

## Create a first sysadmin

```sh
docker-compose exec ckan bash
ckan -c /etc/ckan/ckan.ini sysadmin add demouser email="demouser@email.com" name=demouser
```

Login to the web app with the username and password from the previous step, then create an organization.