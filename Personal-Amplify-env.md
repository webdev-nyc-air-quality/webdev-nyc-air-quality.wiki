1. On the AWS website, Navigate to IAM  to create a user, `webdev-<name>-admin`, ex. webdev-ian-admin
    * Check "Programmatic access"
    * Click "Next: permissions"
    * Click "Attach existing policies directly"
    * Search for "AdministratorAccess", you might see at the top of the list
    * Check "AdministratorAccess"
    * Click "Next: tags"
    * Click "Next: review"
    * Click "Create user"
    * Download the csv file
1. Run `amplify configure`
    * Press enter
    * Select "us-east-1"
    * Type username from the CSV file
    * Type access id from the CSV file
    * Type secret access key from the CSV file
    * Type profile name, I recommend using your username, `webdev-<name>-admin`
1. Run `amplify env add`
    * Type n, to not use an existing env
    * Type `env<name>`, ex. envian, as name for new env
    * Press enter to use a AWS profile
    * Select `webdev-<name>-admin` as profile
      * This step should take 30 sec to execute
1. Run `git status`
    * One file should be changed: `amplify/team-provider-info.json`
    * Run `git commit -am "Add personal Amplify env"`
    * Push to your fork, make a PR
1. Run `amplify push`
    * This step should take 3 min to execute
1. To switch between the team and personal env run
    * `amplify env checkout envwebdev`
    * `amplify env checkout env<name>`
