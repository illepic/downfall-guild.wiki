## Approach
After trying to do a straight upgrade on the existing site, it was determined we'd port content into a fresh Drupal 7 install instead. Mainly using the [Migrate](http://www.drupal.org/project/migrate), [Migrate D2D](http://drupal.org/project/migrate_d2d), and [Features](http://www.drupal.org/project/features), we can build up a much cleaner platform - and remove 5 years of cruft and fluff.

* The custom migrate module is migratedf
* The custom features module is migratedf_features

## Useful commands
* Use rsync (from within local/htdocs/downfal/d6) to PULL FROM REMOTE: `rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/ ./`
* Zip all and hidden files from downfall dir to temp proj folder on server (after ssh in): `tar cvzf ~/projects/df-up/df_files.tar.gz ~/webapps/downfall_drupal/`
* db dump: `mysqldump -u illepic_downfall -p illepic_downfall | gzip > df.sql.gz`

## Important links
* [Commonly implemented migration methods: prepareRow(), prepare(), complete(), createStub();](http://drupal.org/node/1132582)

## Repository Explanation

First off, we're using subtrees for Drupal 7, PatternLab and the original Drupal 6 existing site. [See this article for how to use subtrees](https://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/).

Folder structure:

* drupal - holds the d6 and d7 sites.
* redesign - patternlab work

## Databases

The drupal 6 db is everything: this is gold, save a backup regularly. We are pulling into a "blank" d7 site for migration testing.

## Migration Outline

[See the list here for D2D migrations (bottom).](http://drupal.org/node/1813498)

1. Input formats - DONE
1. Role migration - DONE
1. User migration - DONE
1. File migration - DONE
  * ensure that the folder "d6files" is symlinked from the original d6 site
  * may require this patch to Migrate: http://drupal.org/node/1901648
1. User Picture migration - DONE
    - may require this patch to Migrate: http://drupal.org/node/1901648
1. Taxonomy term migration - DONE
1. Node migration
    - Blogs - DONE
    - Pages - DONE, merged to Article
    - Stories - DONE, merged to Article
    - Guild apps - DONE, includes image field mapping (POSSIBLY move to Media module for images once it's working below)
    - Forum Posts - DONE, a little re-org is necessary (at term level).
        - Migrate module has a shitty time with line 1234ish (if (!$destids)) ..., comment out to continue
    - Events - DONE, both old types merged into new Event type
    - Book pages - DONE, All content comes over BUT Hierarchy is not, fix query to set.
    - Images (nodes from Image module)
        - setting the d6files symlink is very important
        - The image_assist embeds are now handled with a parent class that filters to media json
        - Remove all the Image "gallery grid, preview, thumbnail" file entries (after full migration)
        - Media needs these display modes visible, don't forget these fuckers: https://www.dropbox.com/s/5da8nyaq6k5c3sb/Screenshot%202014-03-19%2001.11.00.png
        - "Teaser" node type gets "stuck" need to set filefield to another file display type (off of teaser, to something else, back to teaser)

    - Organic Groups (raids)
        - UPDATE 10/9/2013: Just make a migration that runs a query, creates nodes, assigns users/content. Should probably run first.
        - THIS REQUIRES UPGRADING OG IN D6 TO THE LATEST VERSION
        - We have to copy the og d6 tables to the DRUPAL 7 database, possibly, og_migrate_api() in og.module.
        - D6 tables it's looking for: demo_d6 > d6_og, demo_og_ui > d6_og_ui, demo_og_ancestry > d6_og_ancestry
        - Basically, OG migrate is looking for tables IN our database, it's not connecting to external database. Might be able to get around this with more experiments.
        - Must delete og rows in field_config_instance, otherwise, can't enable og after uninstalling
1. Comment migration - ALL COMMENTS NEED image_assist solved first (so all Image migrated)
    - Blog
    - Pages
    - Stories
    - Guild apps
    - Forums posts
    - Events
    - Book pages - A lot of nodes do not exist, fixing above
    - Images
    - Organic groups
1. Menu migration

## Steps
1. Rsync all files down into local d6 site `cd drupal/d6/sites/www.downfallguild.org/files && rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/sites/www.downfallguild.org/* ./`