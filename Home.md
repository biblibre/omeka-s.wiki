# Omeka S

As many of you know, we at the Roy Rosenzweig Center for History and New Media have been busy working on the next generation of Omeka, Omeka S.

Omeka S is different from Omeka Classic (aka, the 2.x series) in several respects, both in conception and in technology stack. 

The two primary conceptual differences are that 1) it aims to be ‘multisite’, fitting the needs of institutions that need to deploy many Omeka sites from one installation, and 2) it aims to have better interoperability with other systems, such as Fedora, DSpace, and Linked Open Data.

More details about the evolving shape of Omeka S can be found on the ["What to expect in Omeka S" page](https://github.com/omeka/omeka-s/wiki/What-to-expect-in-Omeka-S) and in the [README file](https://github.com/omeka/omeka-s/blob/develop/README.md).

## End User Information

The [End User Documentation](https://github.com/omeka/omeka-s-enduser) has its own [repository](https://github.com/omeka/omeka-s-enduser).

Specific pages include:
* [Glossary of Omeka S Concepts](https://github.com/omeka/omeka-s-enduser/blob/master/glossary.md)
* [Admin Dashboard](https://github.com/omeka/omeka-s-enduser/blob/master/admin-dashboard.md)
* [Items](https://github.com/omeka/omeka-s-enduser/blob/master/content/items.md)
* [Item Sets](https://github.com/omeka/omeka-s-enduser/blob/master/content/item-sets.md)
* [Vocabularies](https://github.com/omeka/omeka-s-enduser/blob/master/content/vocabularies.md)
* [Resource Templates](https://github.com/omeka/omeka-s-enduser/blob/master/content/resource-template.md)
* [Users](https://github.com/omeka/omeka-s-enduser/blob/master/users.md)
* [Modules](https://github.com/omeka/omeka-s-enduser/blob/master/modules/modules.md)
* [Jobs](https://github.com/omeka/omeka-s-enduser/blob/master/jobs.md)
* [Sites](https://github.com/omeka/omeka-s-enduser/blob/master/sites/sites.md)
* [Settings](https://github.com/omeka/omeka-s-enduser/blob/master/settings.md)

## Releases

Current packaged releases of Omeka S are available on the [releases page](https://github.com/omeka/omeka-s/releases).


## Technology Stack

The technology stack requirements for Omeka S move to significantly more contemporary practices and technologies.

### Requirements
* Linux
* Apache
* MySql 5.5.3+ and the MySQL driver for PDO
* PHP 5.5+ (the latest stable version preferred) and the PHP extensions for PDO


## For Developers

Developer documentation is currently in this GitHub wiki.

Developers will also be interested in browsing the code for Omeka S modules in the [modules organization](https://github.com/omeka-s-modules).

### Libraries Used

Omeka uses the following libraries, among others:

* [Zend Framework 2](http://framework.zend.com/)
* [Doctrine 2](http://www.doctrine-project.org/)
* [EasyRdf](http://www.easyrdf.org/)
* [PHPUnit](https://phpunit.de/)
* [jQuery](http://jquery.com/)