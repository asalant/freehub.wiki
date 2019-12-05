For information on how to make changes to Freehub, see the [[Freehub Developer Guide]]. This document is for administrators only.

For http://freehub.bikekitchen.org, Freehub is deployed on Engine Yard AppCloud from the 'release' branch of this GitHub project. http://freehub-staging.bikekitchen.org is also available for testing.

## Deploying

Use the [AppCloud dashboard](https://cloud.engineyard.com/dashboard) to trigger new stage and production deploys. 

## Command Line

You may also trigger deploys with [GitHub post-commit hooks](http://docs.engineyard.com/howtos/howto-deploy-your-app-from-github-with-a-post-commit-hook).

To merge master to the stable release branch and deploy to staging:

```
git checkout release
git merge -m"[deploy Freehub_Staging migrate] Deploy release branch to staging" master 
git push origin release
```

To release the stable release branch to production:

```
git checkout release
git commit --allow-empty -m"[deploy Freehub_Production migrate] Deploy release branch to production" 
git push origin release
```

## Configuration

### Database

EngineYard handles configuring connections to production and staging databases.

### Email

We use SendMail to send emails in production that is configured on EngineYard using [this Chef recipe](https://github.com/engineyard/ey-cloud-recipes/tree/master/cookbooks/ssmtp). [This page](https://support.cloud.engineyard.com/hc/en-us/articles/205407438-Customize-Your-Environment-with-Chef-Recipes) has more information on using Chef with EngineYard.

Basic steps for next time a new environment is set up:
* Check out `ey-cloud-recipes`
* Edit `cookbooks/main/default.rb` to enable `ssmtp`
* `gem install engineyard`
* `ey recipes upload -e Freehub_v4_Production`
* Apply changes to the environment from the EY dashboard
* Copy `/data/ssmtp/ssmtp.conf` from an existing environment using `scp` (`sudo mv ssmtp.conf /data/ssmtp/ssmtp.conf` on the destination instance once the file is there)
* Done
