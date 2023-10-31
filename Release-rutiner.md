Step-by-step: 

 

1 Commit changes: 

Git add . 

 

Git commit –S –m "commit message" 

 

2 Push changes to github: 

 

Git push origin main 

 

3 Optional: Check for outdated dependencies: 

 

devbox npm outdated 

 

If outdated dependencies > 0: 

 

devbox npm update 

 

Git add package.json package-lock.json 

Git commit –S –m "update dependencies" 

Git push origin main 

 

4 Update version number: 

 

Auto-increment with either major, minor or patch depending on the update 

 

devbox npm version (major, minor or patch) 

 

Or 

 

devbox npm version 1.2.3 

 

(insert your own version number) 

 

5 The previous step created a new commit and tag that you will need to push: 

 

Git push origin main 

 

Git push origin --tags 

 

 

6 If you are not logged in: 

 

devbox npm login 

 

7 publish the new version: 

 

devbox npm publish 

 


Notes: 

Announce new versions in appropriate channels, changelog, slack etc. 

 

If we need to deprecate the package or certain versions: 

 

devbox npm deprecate @oslokommune/oslo-designsystem@"1.0.0" "Reason for deprecation" 

 