Releasing new versions: 

 

### Test 

 
1. Merge pull request into test 

2. Push test branch 

3. CI/CD will make the test branch available at test.designsystem.ukeweb.io 

 

### Production 

Oslo Designsystem 

git checkout main 

git pull 

Update CHANGELOG 

Update README with new version 

Update package.json with new version 

Commit and push 

Create new release at github.com with the same version as in package.json 

CI/CD workflows will make new versioned CSS and font files available on CDN 

devbox npm login 

devbox npm publish to publish new package version on npm 

Oslo Designsystem Devtools 

Update Oslo Designsystem version in package.json with the same version as above. Set version of devtools in package.json to same version. 

devbox yarn upgrade @oslokommune/oslo-designsystem / devbox yarn install 

Update Changelog 

Commit and push 

Create new release at github.com with the same version as in package.json 

 
Icons 

 

If used directly in stylesheet characters might change so you need to use map `content: map-get(icon-map.$icons, "chevron-right")` 

 

Generate Icon Font 

 

1. Add/remove icon SVG/s in assets directory `/src/assets/icons` 

2. Run icon build script `npm run build:icons` 

3. New fonts, CSS & docs are automatically generated 

4. Add new icons to general/icons/icons.html 

5. Commit and carry on 