eZ Platform Search extension
============================

[![Downloads](https://img.shields.io/packagist/dt/se7enxweb/ezplatformsearch.svg?style=flat-square)](https://packagist.org/packages/se7enxweb/ezplatformsearch/stats)
[![Latest stable](https://img.shields.io/packagist/v/se7enxweb/ezplatformsearch.svg?style=flat-square)](https://packagist.org/packages/se7enxweb/ezplatformsearch)
[![License](https://img.shields.io/github/license/se7enxweb/ezplatformsearch.svg?style=flat-square)](LICENSE)
[![PHP](https://img.shields.io/badge/php-%3E%3D%205.6-8892BF.svg?style=flat-square)](https://secure.php.net/)

eZ Platform Search is a legacy kernel extension that integrates the search engine of the new
stack (Ibexa OSS, Exponential Platform) into the Exponential legacy kernel.

This extension is useful when you run the platform with the legacy administration installed
and you don't want to maintain two search indexes, one for the platform and one for legacy.

7x and Exponential Platform 6
-----------------------------

This is the 7x fork of `netgen/ezplatformsearch`, published on Packagist as
`se7enxweb/ezplatformsearch`. Netgen's repository stays its upstream.

| Line | Branch   | Platform                                                    |
|------|----------|-------------------------------------------------------------|
| 2.x  | `2.x`    | Ibexa 4 and later, Exponential Platform 6.x (Ibexa 6, 7x Synergy 8.2), PHP 8.4 or later |
| 1.x  | `master` | eZ Platform 1.x to 3.x with the legacy bridge, Exponential 6 legacy |

The 2.x line is used by Exponential Platform Legacy 6 through `se7enxweb/site-legacy-bundle`.
Its search plugin reads the `ibexa.spi.search` service, the persistence handler and
`ibexa.api.repository` from the Symfony container; `se7enxweb/site-legacy-bundle` makes those
services public for the legacy kernel.

The package replaces `netgen/ezplatformsearch` at the same version, so a project that required
the old name gets this package without other changes. CI lints it on PHP 8.4, 8.5 and 8.6 and
checks that it resolves together with 7x Synergy 8.2.

This extension is aiming to support only legacy search with `SearchViewHandling` configuration
value set to `default`, thus it will not work if you directly used eZ Find (either in PHP or
templates).

After activating the extension, default legacy search features should continue to work as before
including:

* Search in legacy administration interface
* Search in `ezobjectrelationlist` attribute
* Search in `ezxmltext` embed object dialog
* Reindexing when content is added/updated/deleted in legacy administration

Installation instructions
-------------------------

### Install through Composer

Use Composer to install the extension:

```
composer require se7enxweb/ezplatformsearch:^2.0.0
```

The package replaces `netgen/ezplatformsearch`, so a project that required the old name
can switch to `se7enxweb/ezplatformsearch` without other changes.

### Activate extension

Activate the extension by using the admin interface ( Setup -> Extensions ) or by
prepending `ezplatformsearch` to `ActiveExtensions[]` in `ezpublish_legacy/settings/override/site.ini.append.php` (the legacy kernel root of your installation):

```ini
[ExtensionSettings]
ActiveExtensions[]=ezplatformsearch
```

### Regenerate the legacy autoload array

Run the following from your installation root folder

    php bin/console exponential:legacy:script bin/php/ezpgenerateautoloads.php

Or go to Setup -> Extensions in admin interface and click the "Regenerate autoload arrays" button

Setup cronjobs
--------------

This extension ships with a cronjob to index subtrees of content that have had their visibility updated. The cron needs to be executed using the `exponential:legacy:script` runner.

    php bin/console exponential:legacy:script runcronjobs.php ezplatformindexsubtree
    
In addition to that you should make sure the legacy kernel's `cronjobs/indexcontent.php` is executed as well. This is part of the "main set" of cronjobs executed as:

    php bin/console exponential:legacy:script runcronjobs.php

For further information on setting up cronjobs, see [legacy kernel cronjob documentation](https://doc.ez.no/eZ-Publish/Technical-manual/4.x/Features/Cronjobs/Running-cronjobs).

Searching for content instead of locations
------------------------------------------

By default, the plugin will search for locations.

If you want to use content search, switch the `[SearchSettings]/UseLocationSearch` config in `ezplatformsearch.ini` to `false`.

License
-------

[GNU General Public License v2](LICENSE)

**Official status:** Official Community Project for Exponential 6. Usable with Exponential 6 after review; not yet in the App Store.
