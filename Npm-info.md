Updating with semantic versioning (major.minor.patch): 

 

When updating the package you can either update the version number in the package.json file manually, or you can run: 

 

devbox npm version <update_type> (update type is either: major, minor or patch) 

 

Example: 

Package.json 

{ 

"version" : "1.2.3" 

} 

 

Npm version minor 

 

New package.json: 

{ 

"version" : "1.3.0" 

} 

 

Run: 

devbox npm publish 

 

To publish the new version of the package. 

 

The npm version command will automatically create a commit with the version change and tag the commit with the version number 

 

 

Run: 

devbox npm outdated 

 

Periodically to check for outdated dependencies and update them as needed (VET IKKE OM DETTE ER NOE VI TRENGER Å GJØRE) 

 

 

Announce new versions in appropriate channels, changelog, slack etc. 

 

 

If we need to deprecate the package or certain versions: 

 

devbox npm deprecate @oslokommune/oslo-designsystem@"1.0.0" "Reason for deprecation"