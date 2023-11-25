## First time setup

See first [[Deploying to Production]].

The GitHub and GitLab needs a ssh key for authentication from translate.dokuwiki.org to push and pull. For more detail see [[Git interaction]]. Add the public keys via their web interface. Test connection with `ssh -T git@github.com` etc.

## Regular maintenance

Delete a plugin/template with `bin/console dokuwiki:deleteRepo`. There are some exceptions where the forked remote on https://github.com/dokuwiki-translate and https://gitlab.com/dokuwiki-translate needs a check as well.

