## **This should not apply to most of you**

As mentioned in the README, the Mongo version of the project wasn't yet ready to be deployed in a production environment, so hopefully you haven't done that. If you didn't, or if you haven't yet made any changes to the data in production, then stop reading this article and just follow the instructions in [[How to deploy the Ohana API to your Heroku account]], after pulling the latest code in **all** the Ohana repos and reading the instructions in the README carefully.

If you already made changes in production that would be too time-consuming to re-apply, then follow these steps for updating your production app:

**WORK IN PROGRESS**

1. Pull the latest code from the master branch of this repo, then create a **new** app on Heroku, and deploy.

2. Backup your MongoDB data: instructions coming soon

3. Export the data from MongoDB: instructions coming soon

4. Import the data to Postgres: instructions coming soon

5. The easiest way to point to the new app would probably be to rename or delete the old app, then rename the new app to the old app's name. Alternatively, you could implement a redirect from your old domain to the new one. If you were using a custom domain name, change your DNS settings to point to the new heroku app. More detailed instructions coming soon.