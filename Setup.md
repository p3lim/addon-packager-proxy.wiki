So, you've just deployed the application, and you might ask yourself; what now?  
To finish the setup, please follow the next few steps:

### Step 1: Gathering intel

1. Visit your [dashboard on Heroku](https://dashboard.heroku.com/apps), click on the app you just deployed.
2. Take note of the name of the app, it should be in the top-center of the page.

### Step 2: Connecting the dots

1. Visit your repositories on GitHub that you added in your [addons list](https://github.com/p3lim/addon-packager-proxy/wiki/AddonList) earlier.
  - Alternatively, if you're hosting your addons in a organization, go there instead.
2. In the settings, on the left select `Webhooks & Services`, then `Add webhook` on the right.
3. In `Payload URL`, enter the following: `https://<YOUR_APP_NAME>.herokuapp.com/webhook`
  - If your app was called `horse-potato-7182`, this would become `https://horse-potato-7182.herokuapp.com/webhook`.
4. In `Secret`, add whatever you used for `SECRET_KEY` during the deploy installation.
5. Click the button called `Let me select individual events.`, and make sure `Create` is marked.
6. Finally, make sure that `Active` is marked, then click `Add webhook`.

And you're done!  
Keep in mind that you need to do this for all of the addons you want to use with the tool (unless you're using an organization).

If you want to learn about how to use the changelog feature, see [this wiki article](https://github.com/p3lim/addon-packager-proxy/wiki/Changelog).


### Step 3: Updating

If you want to learn about updating, see [this wiki article](https://github.com/p3lim/addon-packager-proxy/wiki/Updating).