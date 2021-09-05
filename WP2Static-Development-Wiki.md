(work in progress document)

Notes for WP2Static development

# Release process

Scenario: Current `develop` branch is at 7.1.7-dev` and we want to release it as `7.1.7`

 - `rm -Rf vendor && rm composer.lock && composer install && composer run-script test`
 - `commit -m "update dependencies"`
 - `git push`
 - ensure `CHANGELOG.md` contains all the relevant changes since the previous release (`git diff 7.1.6..HEAD`
 - 

 - edit `./wp2static.php`, bumping version number to development version of next planned release version (minor point release if unsure)
 - in this scenario, we'll bump it to `7.1.8-dev` and 