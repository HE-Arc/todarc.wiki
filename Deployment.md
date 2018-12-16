# Installing the webapp

For the installation you need to follow the requirement : 

- https://github.com/HE-Arc/slides-devweb/wiki/Deploiement
- https://github.com/HE-Arc/webapp-server/blob/master/files/laravel/README.md

A simple clone is enough to install the app, but it won't be enough to make it works. Follow the deployment section for that.

If you want fake data to run the app you'll need to run :

```sh
php artisan migrate
php artisan db:seed
```

# Env Variable

The configuration is made through environment variables. You can check the useful variables in the config of the app.

# Deployment

To deploy you'll need to set the git config on the server, to be able to stash. Nothing will be pushed on the server, don't worry.

On your repository you will need to have a deploy branch that will be used for the deployment.

A script called `deploy.sh` is on the repository, it will be used to merge master on deploy, connect in ssh on the server, retrieve all modifications, run migrations, clear cache and compile JS/SCSS.

After running it, the app will be ready to use !

/!\ You will be on the master branch after deployment.