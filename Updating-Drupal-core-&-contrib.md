This page is a work in progress...

## Deployment : Test instance
1. `git checkout` the appropriate tag on the development server.
2. Run `vendor/bin/composer update -o` (updates dependencies in code)
4. Run `vendor/bin/drush cim -y` (imports any new configuration)
3. Run `vendor/bin/drush updb -y` (performs any pending database updates)
