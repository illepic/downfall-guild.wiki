## Approach
Using migrate, migrate_upgrade, migrate_tools, migrate_plus and this guide: https://www.drupal.org/node/2257723

## Useful commands

D6 complete file sync from remote to local, from within Vagrant box (requires SSH password):  

    cd /var/www/df/web/drupal/d6
    rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/ ./

DB dump from hosting webfaction/webapps/downfall_drupal/sites/www.downfallguild.org:

    drush sql-dump --result-file --gzip` (saves dump to webfaction/drush-backups/illepic_downfall)

## Important links
* [Migration of OG 6 to OG 7](https://drupal.org/comment/7784969#comment-7784969)
* [Commonly implemented migration methods: prepareRow(), prepare(), complete(), createStub();](http://drupal.org/node/1132582)
* [See the list here for D2D migrations (bottom).](http://drupal.org/node/1813498)

## Repository Explanation

Folder structure:

* env - Holds the Vagrant box. Run Vagrant commands from here
* project- Vagrant shared directory
  * build - Custom written code goes here
    * dev
      * d6, d7, d8 - Drupal specific custom code
  * web - Auto builds go here, roots of sites served below
    * drupal
      * d6
      * d8
* redesign - patternlab work

## Databases

* D6: see config.yaml
* D8: see config.yaml

How to sync databases from remote?

## Migration Outline

* Visible in local dev site at : /admin/content/migrate/groups/DownfallD2DMigration
* Roughly in order below
* All nodes and comments include parsing of body content to convert embedded images tags to embedded media 2.0 tags

### User pictures
DownfallD2DPictures. DONE. We import user pictures before users.

### D7 Roles
DownfallD2DRoles - DONE. Roles needed for users.

### D7 Users
DownfallD2DUser - DONE. Finally users.
NOTE: NOT DONE. 82 users not transferring. FIX.

### D7 File migration
DownfallD2DFiles - DONE. Note: d7/sites/default/d6files symlinks to "../../../d6/sites/www.downfallguild.org/files" (This is in git already)

### D7 Taxonomy term migration
* WoW - DownfallD2DTermWoW - DONE
* Gallery - DownfallD2DTermGallery - DONE
* Forums - DownfallD2DTermForums - DONE

### D7 Node migration - Blog
* Blogs - DONE

### D7 Node migration - Organic Groups (raid)
DownfallD2DNodeRaid. DONE.
We import all Raid nodes (with are themselves Organic Groups) first. Features ensures they are set as "Group nodes". The nids here are used by other group content nodes to determine if they are members of this node. https://drupal.org/node/2023273. Every node type below that might be group content has a migration that follows it to set it's group.

### D7 Node migration - Page
* Pages - DONE, merged to Article. Can optionally be group content.

### D7 Node migration - Story
* Stories - DONE, merged to Article. Can optionally be group content.

### D7 Node migration - GuildApp
* Guild apps - DONE.

### D7 Node migration - Forum
* Forum Posts - DONE, a little re-org is necessary (maybe not?)

### D7 Node migration - Date
* DownfallD2DNodeDate
* DownfallD2DNodeDateOld

### D7 Node migration - Book
DownfallD2DNodeBook - DONE, All content comes over BUT Hierarchy is not. Just fix by hand after launch.

### D7 Node migration - Image
DownfallD2DNodeDfImage - DONE
* Nodes from Image module.
* The image_assist embeds are now handled with a parent class that filters to media json
* Remove all the Image "gallery grid, preview, thumbnail" file entries (after full migration)
* Media needs these display modes visible, don't forget these fuckers: https://www.dropbox.com/s/5da8nyaq6k5c3sb/Screenshot%202014-03-19%2001.11.00.png
* "Teaser" node type gets "stuck" need to set filefield to another file display type (off of teaser, to something else, back to teaser)

### D7 Comment migration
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

## Files

Rsync all files down into local d6 site:

    cd drupal/d6/sites/www.downfallguild.org/files && rsync -zvrP illepic@direct.illepic.com:webapps/downfall_drupal/sites/www.downfallguild.org/files/* ./`

# D8 Migration

Symlink from web to build:

    cd project/web/drupal/d8/modules/
    ln -s ../../../../build/dev/d8/modules/custom custom

Enable migrate, migrate_plus, migrate_upgrade, migrate_tools

    drush en migrate migrate_plus migrate_upgrade migrate_tools -y

Set up first migrate analysis

    drush migrate-upgrade --legacy-db-url="mysql://dfdbuser:dfdbpass@127.0.0.1/downfall_d6" --legacy-db-prefix="demo_" --legacy-root="http://d6.local.downfallguild.org" --configure-only

## D8 Import in the following order:

* d6_filter_format // NOTE: stop here and delete/dupes and resave all to remove dead filters
* d6_user_role
* user_picture_file
* user_picture_field
* user_picture_field_instance
* user_picture_entity_display
* user_picture_entity_form_display
* d6_user // All user picture fields must come before user import
* user_profile_field
* user_profile_field_instance
* user_profile_entity_display
* user_profile_entity_form_display
* d6_profile_values
* d6_file
* d6_imagecache_presets (Work with the order here around getting images to show correctly)
* d6_taxonomy_vocabulary
* d6_taxonomy_term
* d6_node_type
* d6_node_settings
* d6_view_modes
* d6_field
* d6_field_instance
* d6_field_instance_widget_settings
* d6_field_formatter_settings
* d6_upload_field
* d6_upload_field_instance
* d6_comment_type
* d6_comment_field
* d6_comment_field_instance
* d6_node__image
* d6_node_revision__image
* d6_node_blog
* d6_nod_revision__blog