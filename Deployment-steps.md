## Deploy resources
* Go to serverless *api-resources* app
* sls deploy --stage <stage>
* Immediately turn off the Cron job in CloudWatch

## To migrate users into the app, follow these steps:
* Ensure all Auth0 client settings are the same as per DEV; this should already be the case for PROD, as TEST works
* All users and Accounts are already in TEST. Accounts and subscriptions will have 
* Take a list of all users currently in the DB, including their accounts and user profiles (+ Auth0 id)
* Recreate all accounts in Dynamo, with minimum properties (check the model for these). Use shortid to generate some Ids.
* Recreate all users in Dynamo, with minimum properties (check the model for these). Ensure each user has the correct account Id. Designate one user as account owner.
* Update the Auth0 user app_metadata with the account id for all users.

## Deploy the API
This creates the API endpoints and schedules the datasync job for the environment. Go and check that the cron job has been activated. Pause the job. It must wait until the Cliniko API keys are in place.
* Go to serverless *backend* app
* sls deploy --stage <stage>

## Check DB warehouse access
* Ensure that all *master_<stage>* users can access Aurora, and that they can create/change users. Basically, make sure permissions are same as *master_dev*
* Create all DataAccess accounts for Accounts. Update passwords to match what's in Aurora already. Consult Dropbox files for these, or just reset. If you reset, be sure to reset Metabase data sources too.
* Restrict access to data warehouse SG for Lambdas and for Metabase and from current IP and for data sync instances. Nothing else is allowed to touch data warehouse DB.
* Apply table/view updates to the relevant schema for Cliniko data.

## Stripe
* Create the Stripe customer and add ID to Account
* Apply discount voucher
* Subscribe to Access

## Xero
* Create Xero contacts and add ID to Account

## Cliniko
* Create Cliniko links to accounts

## Data sync
* Create DataSync links to accounts - retain existing db usernames

## Metabase
* Create Metabase links to accounts

## Upload Chrome extension
* Ensure the correct version is in the manifest - dev/test/prod. This dictates which set of env vars will be loaded.
* Ensure correct env referenced in index.html
* Once uploaded, wait for publishing.
* Add the extension ID to Auth0 allowed callbacks.

## Auth0
* Ensure JWT expiry is set to same as DEV/TEST

## Deploy App
* Cliniconnect app also needs to be deployed to S3. Run gulp, after updating deployment bucket.
* Cloudfront distribution should also be invalidated.

## Activate DataSync cron
* Need to ensure that this will run correctly and as anticipated.
* Deploy to TEST and watch for a few days. Any errors should be auto-emailed to admin.

_Send emails to all concerned_