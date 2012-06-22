Downfallguild.org is moving from Drupal 6 to Drupal 7! This project will help manage that.

It’s time to make downfallguild.org realize a lot more of it’s potential. Being primarily a World of Warcraft guild-focused site these last 5 years, downfallguild.org needs to start transitioning to a post-WoW gaming community. With a forming consensus that WoW may be heading into its twilight, downfallguild.org needs to adapt and grow with the community. For the site, this growth includes features like being able to choose what games you’re a part of (choosing a “context” for the site), more ways to indicate what characters you play, and better raid/group utilities.

## Approach
After trying to do a straight upgrade on the existing site, it was determined we'd port content into a fresh Drupal 7 install instead. Mainly using the [Migrate](http://www.drupal.org/project/migrate) module and [Features](http://www.drupal.org/project/features), we can build up a much cleaner platform - and remove 5 years of cruft and fluff.

* The custom migrate module is migratedf
* The custom features module is migratedf_features

## Useful commands
* Use rsync (from within local/htdocs/downfal/d6) to PULL FROM REMOTE: `rsync -zvr illepic@downfallguild.org:webapps/downfall_drupal/ ./`
* Zip all and hidden files from downfall dir to temp proj folder on server (after ssh in): `tar cvzf ~/projects/df-up/df_files.tar.gz ~/webapps/downfall_drupal/`

## Important links
* [Commonly implemented migration methods: prepareRow(), prepare(), complete(), createStub();](http://drupal.org/node/1132582)

## Migration Outline
1. Vocabularies: DONE
1. Taxonomy terms with hierarchy: Working
  * Issue: Referencing a parent term before the term exists causes un-hierarchical terms. Stubs should help, but seem to be a little busted.
1. Users: Not done
1. Files
1. The Issue of Image/image_assist
  * Use img_assist_convert.php to convert img_assist markup to html
  * This will MOST LIKELY be done in migrate module instead.
1. Blogs
  * Will not be OG
1. Book pages
  * Will not be OG
1. Pages
  * Will not be OG
1. Stories
  * Will not be OG
1. Guild apps
  * Will not be OG
1. Organic Groups (Raid Groups)
1. Image
1. Forums
1. Events / Raid Events