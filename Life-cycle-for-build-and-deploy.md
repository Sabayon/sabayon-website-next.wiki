We are using CircleCI together with rsync for our deployment.

Therefore, log into CircleCI with GitHub and visit the [deployment page](https://circleci.com/gh/Sabayon/sabayon-website-next) to see the current build status.

It basically installs Hugo, runs its build command and pushed the changes to `gh-pages` branch.
That means, you can see it in an instant at https://sabayon.github.io/sabayon-website-next/

Every 15 minutes a rsync command will look for changes to copy to https://next.sabayon.org/
Keep in mind, that we have CloudFront in place, so you could see a stalled cache.

The same process basically applies for the [production site repo](https://github.com/Sabayon/w0h000).