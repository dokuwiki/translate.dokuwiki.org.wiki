The translation tool uses an installed git binary to interact with remote git repositories.
Single git commands are wrapped in the [GitService](https://github.com/dom-mel/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Services/Git/GitService.php) and the [GitRepository](https://github.com/dom-mel/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Services/Git/GitRepository.php).



## Token for access to GitHub user account
At https://github.com/settings/tokens a token can be registered for a GitHub user account, which allows to use the GitHub API as that user by the translation tool. The permission `repo` is enough. The forks are stored in this user account. 

## Separated user account for testing, next to your normal GitHub account
Pull requests are performed authenticated by a ssh key, while using the git commands. So not directly via the API.

For development purpose it is may helpful to setup a second git account. [This blogpost](http://sampreshan.svashishtha.com/2012/05/20/quicktip-github-multiple-accounts-access-with-ssh/) describes how to setup multiple ssh keys for multiple GitHub accounts.

### Example multiple account setup

For the test user you create an own ssh key, and add the public key to the GitHub user account of your test user. For more details about setting up ssh: https://help.github.com/en/articles/connecting-to-github-with-ssh

Next, create on your machine a config for ssh in the file: ~/.ssh/config

    Host github.com
      HostName github.com
      User git
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/fileofyourmainkey
    
    Host translationtool.github.com
      HostName github.com
      User git
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/fileofyourtestaccountkey

You can test the connection with:

    ssh -T git@translationtool.github.com

This should return a short message with the name of your test user. If not, the configuration is not complete. 

    Hi translation-tester! You've successfully authenticated, but GitHub does not provide shell access.

For more details, a verbose connection test:

    ssh -vT git@translationtool.github.com

