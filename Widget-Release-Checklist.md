This checklist should be used for each pull request before a new widget version is released.  Copy it to the pull request and go through it.

* [ ] Tests Pass
* [ ] If test coverage increased, minimum is updated to current coverage
* [ ] Tested in current Chrome
* [ ] Tested in current Edge
* [ ] Tested in current Safari
* [ ] Tested in current Firefox
* [ ] Tested in IE 11
* [ ] Tested with chromevox
* [ ] Tested with VoiceOver
* [ ] install.yaml values correct for this widget
* [ ] install.yaml `supported_data` matches the type of questions you want to import
* [ ] demo qset is a good example of typical use case
* [ ] demo qset exemplifies as many of the widget's features as it can
* [ ] .wigt file installs without errors
* [ ] `yarn build` creates a widget package
* [ ] `yarn test` runs tests and coverage
* [ ] `yarn start` runs the widget dev kit
* [ ] Travis file exists and will runs tests, build, and deploys release files
* [ ] package.json version matches the release tag (use `yarn version` for this)
* [ ] package.json contains correct description, title, license etc.
* [ ] readme.md is in place, up to date, and follows the [template](https://github.com/ucfopen/materia-template-widget/blob/master/README.md)
* [ ] widget icon is included and uniqe
* [ ] current creator & player properly handle older versions of the qset if there are any (use unit tests for this)
* [ ] widget uses the most recent version of the MWDK
* [ ] yarn.lock or package-lock.json is included an up to date in git
* [ ] if using angularjs - try to use the [same version used on Materia](https://github.com/ucfopen/Materia/blob/master/fuel/app/config/js.php#L11)