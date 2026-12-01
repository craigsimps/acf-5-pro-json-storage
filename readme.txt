=== ACF 5 Pro JSON Storage ===
Contributors: craigsimps
Donate link: http://designed2.co.uk/
Tags: acfpro, save, location, json, storage
Requires at least: 3.5.0
Tested up to: 4.0
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Stable tag: 1.0.0

Retired: back up this plugin's acf-json folder before updating, replacing or deleting it. Use ACF's built-in Local JSON filters instead.

== Description ==

= Retirement and safe migration =

I'm retiring this plugin and won't be maintaining it. Current Advanced Custom Fields, including the free version, supports Local JSON through the built-in `acf/settings/save_json` and `acf/settings/load_json` filters. ACF Pro is not required for this feature.

**Back up this plugin's `acf-json` folder before updating, replacing or deleting it.** Generated JSON is stored inside the installed plugin directory. Replacing that directory can delete files which are not included in the downloaded plugin package. Deactivating the plugin also stops it loading that folder.

Configure a replacement location owned by your site, outside downloaded plugin directories, using both ACF filters in a site functionality plugin or mu-plugin. Create the destination directory and check that your server can write to it. Copy your JSON files there before switching over; do not move or delete your only copy.

This plugin removes ACF's default theme JSON load path. Preserve that behaviour during migration unless you deliberately want to load theme JSON too. Check other JSON filters and resolve duplicate group keys before changing load paths.

With the old plugin inactive, check that your groups and fields load from the replacement location, existing values display correctly, and saving a field group writes JSON to the new folder. Only then remove this plugin.

Keep file and database backups. JSON contains field definitions, not the entered field values; those are separate data stored in the database. Database definitions may be recoverable, but JSON-only definitions need their own file backup. This notice does not migrate files or notify every installed user.

= About the original plugin =

Version 1.0.0 changes ACF's JSON save and load paths to this plugin's `acf-json` folder so field groups can live outside a theme. That storage location is why I recommend migrating rather than installing or replacing this plugin.

= ACF documentation =

* [Local JSON: save and load filters](https://www.advancedcustomfields.com/resources/local-json/)
* [Synchronized JSON](https://www.advancedcustomfields.com/resources/synchronized-json/)

== Installation ==

This plugin is retired. For existing installations, follow the backup and migration guidance above before updating, replacing or deleting it. For a new site, configure ACF's built-in Local JSON filters in site-owned code instead.

== Changelog ==

= 1.0 =
* Initial Commit.
