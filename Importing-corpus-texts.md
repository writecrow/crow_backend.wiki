New texts can be added to an existing corpus database, and updated texts can also be imported, assuming the import command is set to overwrite texts already in the system that match the filename, which is used as the corpus text's unique identifier.

However, in some instances, updated texts may contain *new* filenames, so this update import would not be possible. Therefore, let's first outline the steps for doing a fresh import

## Overview of import steps
1. (`ssh <user>@<host> && cd public_html/api && vendor/bin/drush cr && vendor/bin/drush sql-dump > YYYYMMDD.sql`) Download the live database from the production server. 
1. `lando db-import <filename>` (Import that database into the local development site)
1. Clear data before importing:
  - UA: `lando drush cr && lando drush corpus-wipe --institution="147" && lando drush corpus-word-wipe && lando drush corpus-lemma-wipe`
  - Purdue: `lando drush cr && lando drush corpus-wipe --institution="7" && lando drush corpus-word-wipe && lando drush corpus-lemma-wipe`
  - NAU: `lando drush cr && lando drush corpus-wipe --institution="382" && lando drush corpus-word-wipe && lando drush corpus-lemma-wipe`
1. `lando db-export YYYYMMDD-pre-import.sql` (Create a database snapshot of this (i.e., prior to doing the import) to save time retesting if anything should go wrong.)
1. Locate all corpus text files to be imported in `corpus_data`
1. Run `count.sh` to check for duplicate files
1. Run `find corpus_data -mindepth 1 -type f -name "*.txt" -printf x | wc -c` to check that the expected import number will match
1. Import the texts `lando drush corpus-import /app/corpus_data`
1. Check for duplicate text: `lando drush corpus-dedupe`
1. Check for missing imports: `sh filelist.sh && mv corpus_data/provided_files.txt provided_files.txt && lando drush corpus-dedupe-provided`
1. After this has completed, you can check that the number of texts imported match the expected number from the script output.
1. `lando db-export YYYYMMDD-pre-deploy.sql` (Create a database snapshot of this (i.e., prior to doing search indexing) to save time retesting if anything should go wrong.)
1. Create search indices locally: `lando drush cwc && lando drush clc`
1. Check [assignment map for updates](https://docs.google.com/spreadsheets/d/15pbq-M-KHzTlD8CiExVNtzsSOmG6wNuCHz8Fe3fYYEc/edit?gid=1088166329#gid=1088166329)
1. Verify that the local consumer OAuth endpoints are pointing to the correct location (`lando drush config-get simple_oauth.settings --include-overridden`)
1. Spin up the frontend locally: `cd ~/Sites/crow_frontend && ng serve`, 
1. Interact with the frontend & verify the corpus numbers & metadata numbers look correct.
1. Navigate to https://api.corporaproject.org/corpus_search and populate the JSON in the frontend to update the [total number of corpus texts displayed on the homepage](https://github.com/writecrow/crow_frontend/blob/master/src/app/home/home.component.html#L6) to match the new imported number
1. Export the database `lando db-export YYYYMMDD-deploy.sql` (from the remote server, this can be done via `mysql -u <username> -D <databasename> < YYYYMMDD-deploy.sql`)
1. To prevent production server downtime, have two databases on the production server that can be switched. Switch the database endpoint in `sites/default/settings.local.php` to the database that was recently imported.
1. Clear the cache (`vendor/bin/drush cr`)
1. Verify that the remote consumer OAuth endpoints are pointing to the correct location (`vendor/bin/drush config-get simple_oauth.settings --include-overridden`)