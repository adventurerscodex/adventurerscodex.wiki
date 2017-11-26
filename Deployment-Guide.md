# Not relevant after December 15, 2017

# Dependencies
- Has to be run on mac or linux
- For Mac: ```brew install gnu-tar --with-default-names```

# Version Deployment

*Below are the steps for deploying a new feature branch to the production version of Adventurer's Codex.*

## Merge Feature Branch to Develop
- Update Changelog
- Create PR for current feature branch to develop.
  - Once created, test and merge if correct
- Update version number in settings.js and package.json

## Prep Develop 
- Create new version tag on develop
  - Add version notes from changelog

## Build Develop to Master
- Clone repo or (just develop branch) locally
  - Delete old master locally (if it exists)
- Create new branch off of develop called master
- Turn off branch protection on the master branch
- Run the following:

```bash 
$ npm run deploy
```
- Test locally
- Run the following:
```bash
$ git add -f bower_components
$ git add .
$ git commit -am "{{Useful message here}}"
$ git push -f origin master
```
- Purge the cache on CloudFlare (to avoid caches of previous versions corrupting the new version)
- Reenable branch protection on master

Congratulations! You've successfully deployed a new version of Adventurer's Codex!