## Outstanding items
* Permissions for forums
* Get Media WYSIWYG module enabled in Features, get its input filter (on filtered and full html input formats) into features as well - CHANGE FROM media_preview TO SOMETHING SAFER (media_preview is used within the UI for media images)
* DONE: Raid content migration: Forums, Dates, Images.
* DONE: Polls? (No)
* DONE (works fine): Circle back around to file imports
* DONE: Migrate organic groups nodes + user membership + content membership (Solution: https://drupal.org/node/2023273)
* DONE: Finish raid field migration

## Approach
After trying to do a straight upgrade on the existing site, it was determined we'd port content into a fresh Drupal 7 install instead. Mainly using the [Migrate](http://www.drupal.org/project/migrate), [Migrate D2D](http://drupal.org/project/migrate_d2d), and [Features](http://www.drupal.org/project/features), we can build up a much cleaner platform - and remove 5 years of cruft and fluff.

* The custom migrate module is migratedf
* The custom features module is migratedf_features

## Useful commands
* Use rsync (from within local/htdocs/downfal/d6) to PULL FROM REMOTE: `rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/ ./`
* Zip all and hidden files from downfall dir to temp proj folder on server (after ssh in): `tar cvzf ~/projects/df-up/df_files.tar.gz ~/webapps/downfall_drupal/`
* db dump from webfaction/webapps/downfall_drupal/sites/www.downfallguild.org: `drush sql-dump --result-file --gzip` (saves dump to webfaction/drush-backups/illepic_downfall)

## Important links
* [Migration of OG 6 to OG 7](https://drupal.org/comment/7784969#comment-7784969)
* [Commonly implemented migration methods: prepareRow(), prepare(), complete(), createStub();](http://drupal.org/node/1132582)
* [See the list here for D2D migrations (bottom).](http://drupal.org/node/1813498)

## Repository Explanation

First off, we're using subtrees for Drupal 7, PatternLab and the original Drupal 6 existing site. [See this article for how to use subtrees](https://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/).

Folder structure:

* drupal - holds the d6 and d7 sites.
* redesign - patternlab work

## Databases

The drupal 6 db is everything: this is gold, save a backup regularly. We are pulling into a "blank" d7 site for migration testing.

## Migration Outline

* Visible in local dev site at : /admin/content/migrate/groups/DownfallD2DMigration
* Roughly in order below
* All nodes and comments include parsing of body content to convert embedded images tags to embedded media 2.0 tags

### User pictures
DownfallD2DPictures. DONE. We import user pictures before users.

### Roles
DownfallD2DRoles - DONE. Roles needed for users.

### Users
DownfallD2DUser - DONE. Finally users.

### File migration
DownfallD2DFiles - DONE. Note: d7/sites/default/d6files symlinks to "../../../d6/sites/www.downfallguild.org/files" (This is in git already)

### Taxonomy term migration
* WoW - DownfallD2DTermWoW - DONE
* Gallery - DownfallD2DTermGallery - DONE
* Forums - DownfallD2DTermForums - DONE

### Node migration - Blog
* Blogs - DONE

### Node migration - Organic Groups (raid)
DownfallD2DNodeRaid. DONE.
We import all Raid nodes (with are themselves Organic Groups) first. Features ensures they are set as "Group nodes". The nids here are used by other group content nodes to determine if they are members of this node. https://drupal.org/node/2023273. Every node type below that might be group content has a migration that follows it to set it's group.

### Node migration - Page
* Pages - DONE, merged to Article. Can optionally be group content.

### Node migration - Story
* Stories - DONE, merged to Article. Can optionally be group content.

### Node migration - GuildApp
* Guild apps - DONE.

###  Node migration - Forum
* Forum Posts - DONE, a little re-org is necessary (maybe not?)

### Node migration - Date
* DownfallD2DNodeDate
* DownfallD2DNodeDateOld

### Node migration - Book
DownfallD2DNodeBook - DONE, All content comes over BUT Hierarchy is not. Just fix by hand after launch.

### Node migration - Image
DownfallD2DNodeDfImage - DONE
* Nodes from Image module.
* The image_assist embeds are now handled with a parent class that filters to media json
* Remove all the Image "gallery grid, preview, thumbnail" file entries (after full migration)
* Media needs these display modes visible, don't forget these fuckers: https://www.dropbox.com/s/5da8nyaq6k5c3sb/Screenshot%202014-03-19%2001.11.00.png
* "Teaser" node type gets "stuck" need to set filefield to another file display type (off of teaser, to something else, back to teaser)

### Comment migration
Image assist -> media blob appears to work!
* Blog
* Pages
* Stories
* Guild apps
* Forums posts
* Events
* Book pages - A lot of nodes do not exist, fixing above
* Images
* Organic groups

### Menu migration

## Steps
1. Rsync all files down into local d6 site `cd drupal/d6/sites/www.downfallguild.org/files && rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/sites/www.downfallguild.org/* ./`
2. Enable DF features module, which will enable a lot of other modules.