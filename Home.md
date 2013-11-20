Downfallguild.org is moving from Drupal 6 to Drupal 7! This project will help manage that.

It’s time to make downfallguild.org realize a lot more of it’s potential. We're moving to Drupal 7 and the primary goal is to migrate content, refactor functionality and simplify across the board.

## Approach
After trying to do a straight upgrade on the existing site, it was determined we'd port content into a fresh Drupal 7 install instead. Mainly using the [Migrate](http://www.drupal.org/project/migrate), [Migrate D2D](http://drupal.org/project/migrate_d2d), and [Features](http://www.drupal.org/project/features), we can build up a much cleaner platform - and remove 5 years of cruft and fluff.

* The custom migrate module is migratedf
* The custom features module is migratedf_features

## Useful commands
* Use rsync (from within local/htdocs/downfal/d6) to PULL FROM REMOTE: `rsync -zvr illepic@www.illepic.com:webapps/downfall_drupal/ ./`
* Zip all and hidden files from downfall dir to temp proj folder on server (after ssh in): `tar cvzf ~/projects/df-up/df_files.tar.gz ~/webapps/downfall_drupal/`

## Important links
* [Commonly implemented migration methods: prepareRow(), prepare(), complete(), createStub();](http://drupal.org/node/1132582)

## Migration Outline

[See the list here for D2D migrations (bottom).](http://drupal.org/node/1813498)

1. Input formats - DONE
1. Role migration - DONE
1. User migration - DONE
1. File migration - DONE
    - ensure that the folder "d6files" is symlinked from the original d6 site
    - may require this patch to Migrate: http://drupal.org/node/1901648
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

## Desired Features

1. Rotating Kill Posts on the front page (so no raid feels "topped")
1. Better way to show new posts and latest topics on the front page
1. Showing who in guild streams and who is online
1. Notification for officers when there's a new app

## Design inspiration

1. Huge list: http://bashooka.com/inspiration/flat-web-ui-design/
1. Paragon does guild sites perfectly: http://www.paragon.fi/media
1. Manaflask, does Ensidia: http://manaflask.com/en/
1. Method Guild: http://www.methodwow.com/
1. Blood Legion guild: http://www.bloodlegion.com/ (check out that "needs" widget)
1. WoWInsider: notice the way they use the context images for stuff. gives it that "texture"
1. MacroWoW has good texture and wow-feel: http://macro-wow.com/
1. Dribble
1. Our light, textured style: http://thewirecutter.com/
1. Great usage of fonts. http://blog.shipmentapp.com/
1. FED http://paper.li/neutralthoughts/1353674004
1. Peacock http://peacock.st/
1. This fucking insanity: http://std.li/pastel/home.html#home
1. holy jesus tits https://diy.org/skills/rocketeer
1. rewrite http://readwrite.com/
1. CloudFlare's control panel UI is quite nice.
1. Black Pixel: http://blackpixel.com
1. Kaleidoscope app: http://kaleidoscopeapp.com
1. Font combinations: futura/museoslab - http://ifontyou.com/combos/79
1. Thinkshout's whitespace with semi-contained "sidebar": http://thinkshout.com/blog/2012/01/lev/entity-registrations
1. A really good font, and really good design elements. http://designmodo.com/flat-free/
1. Great typography, good white layout: http://lhmdesign.com/neptune/
1. A site that could be defined as "perfect" http://forecast.io
1. If we want to go the "hexagon" route: http://blog.ansacopeland.com/chatter/2013/3/25/hover-friendly-hexagons
1. I really like the way this header behaves (as well as the whitespace): http://singlebrook.com/blog/creating-custom-beans-in-drupal-part-1
1. http://www.webdesignerdepot.com/ - a lot of content, whitespace, light color but with great design.
1. GRADIENTZ!! http://css3ps.com/
1. Downfall history timeline: http://tympanus.net/codrops/2013/05/02/vertical-timeline/
1. Flat UI: http://designmodo.github.io/Flat-UI/, PRO: http://designmodo.com/flat/
1. Mashable has the perfect layout: http://mashable.com/2013/05/31/bill-nye-qa/?cid=Mash-Product-RSS-Pheedo-All-Partial
1. More really good layout/design from ink: http://ink.sapo.pt/
1. Great flat, content-focused layout: http://listverse.com/2013/01/03/10-deadliest-world-events-in-human-history/
1. Font we should totally use: http://www.fontsquirrel.com/fonts/source-sans-pro
1. I really like the Lato font used body text here: http://thomashunter.name/blog/the-javascript-event-loop-presentation/
1. clearinghouse of great design: http://www.dtelepathy.com/blog/inspiration/40-innovative-ui-concepts-dribbble
1. http://getfireshell.com/