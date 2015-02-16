A new version is out, and you'd probably want to update to it.

There are two methods of doing this, you pick what you want.

## Replacing the app

1. Visit your [Heroku dashboard](https://dashboard.heroku.com/apps), go to the settings and delete your app.  
2. Deploy a new one from the [project page](https://github.com/p3lim/addon-packager-proxy).
 - If you use the **exact** same name for the new app as the old, you can skip step 3.
3. Follow the [rest of the setup](https://github.com/p3lim/addon-packager-proxy/wiki/Setup) again.

This method with ensure that you don't miss any possible environment variable changes.

## The Git way

The app on Heroku is a Git repository, and we can push to it like any other.  
To update manually, execute the following steps locally:

1. Download and install the [Heroku Toolbelt](https://toolbelt.heroku.com/).
2. `heroku login`
  - This is using your normal Heroku credentials.
3. `git clone https://github.com/p3lim/addon-packager-proxy.git`
4. `cd addon-packager-proxy`
5. `git remote add heroku https://git.heroku.com/<app-name>.git`
   - Replace `<app-name>` with the name of your app, for example, if the  
name of your app is "horse-potato-7182", the url should look like this:  
`https://git.heroku.com/horse-potato-7182.git`
6. `git pull origin master`
7. `git push heroku master -f`
8. Wait for everything to finish.

If this is not your first time updating, steps 6 through 8 are sufficient.

This method does *not* make sure you've got the right environment variables, if you update this way you'll have to make sure everything runs smoothly yourself.