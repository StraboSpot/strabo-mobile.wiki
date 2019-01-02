`Detailed build steps for StraboSpot Mobile:`
`******************************************************************************************`

`git clone https://github.com/StraboSpot/strabo-mobile.git`
`rm all .git stuff so it doesn't interfere with ionic git`

`rm -rf .git*`
`mv config.xml config.phonegap.xml`
`mv config.ionic.xml config.xml`

`add platforms:`
`ionic cordova platform add ios`
`ionic cordova platform add android`

`create resources:`
`ionic cordova resources (save to github?)`

`remove platforms:`
`ionic cordova platform remove ios`
`ionic cordova platform remove android`

`remove console plugin from config.xml, package.json (if exists)`

`fix the ionic icon transparency problem:`
`brew install imagemagick`
`find ./resources/ -name "*.png" -exec convert "{}" -alpha off "{}" \;`

`change all occurrences of cordova-sqlite-evcore-extbuild-free to cordova-sqlite-storage in config and package.json`

`Follow steps at ionic.io:`
`******************************************************************************************`
`Create new project`
`Link project:`
`ionic link --pro-id abcdefg123`

`git add .`
`git commit -a -m "Initial commit"`
`git push ionic master`

`Add credential at ionic.io`

`Build package`

`upload ipa to diawi`
