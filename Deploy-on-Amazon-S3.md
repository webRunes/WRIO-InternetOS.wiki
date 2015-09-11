## How This Works

As we are using Travis for code validation, we will configure our travis build to deploy code after successful build completion on Amazon S3. The process looks something like this:

> Code check-in on GIT --> Travis Build triggered --> App deployed on Amazon S3

In this case, deploy means that repository will be copied to Amazon S3 bucket on a particular directory. If we are using this to deploy on both Amazon OpsWorks and S3, then we will have to configure .travis.yml for both OpsWorks and S3.

## S3 Buckets

We are using below buckets for our environmetns:

> wrioos.com == production environment

> dev.wrioos.com == development environment

## Directory Naming Convention

We use repository names as directories under S3 buckets. For example, Directory structure for Titter app will be something like:

> S3://wrioos.com/Plus-WRIO-App/


We have also configured S3 buckets as static websites to serve repository contents from directly S3 storage. So above directory structure also serves as:

> http://wrioos.com/Plus-WRIO-App/

## Configure Travis for OpsWorks Deployment

Travis uses .travis.yml file on the root of the repository to read configurations from. Here is how to configure this file for S3:

1. Login to your server which should contain travis package to continue this configuration.
1. create a file named .travis.yml
1. execute command: travis setup S3 -r webRunes/WRIO-InternetOS
1. A setup wizard will ask Access key, Secret key, S3 Bucket name, and upload directory to configure .travis.yml file. After completion of wizard, you now have S3 deployment configuration.
1. Copy these configurations from .travis.yml file and append them to repository's .travis.yml file.

Your setup is completed. Your new app should deploy on S3 now.