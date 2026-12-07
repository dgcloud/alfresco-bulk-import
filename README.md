<img align="right" width="96px" height="96px" src="https://raw.githubusercontent.com/dgcloud/alfresco-bulk-import/master/icon.png">

# Alfresco Bulk Import Tool

[![Build Status](https://github.com/dgcloud/alfresco-bulk-import/actions/workflows/build.yml/badge.svg)](https://github.com/dgcloud/alfresco-bulk-import/actions/workflows/build.yml)
[![Downloads](https://img.shields.io/github/downloads/dgcloud/alfresco-bulk-import/latest/total.svg)](https://github.com/dgcloud/alfresco-bulk-import/releases)
[![Open Issues](https://img.shields.io/github/issues/dgcloud/alfresco-bulk-import.svg)](https://github.com/dgcloud/alfresco-bulk-import/issues)
[![License](https://img.shields.io/github/license/dgcloud/alfresco-bulk-import.svg)](https://github.com/dgcloud/alfresco-bulk-import/blob/master/LICENSE)

This repository is the **dgcloud** fork of the Bulk Import Tool, maintained for
**Alfresco Content Services 25.3+**. Upstream history and wiki remain useful for
concepts and older releases.

## Compatibility
* Alfresco Content Services / Community **25.3+**
* Java **17** (build and runtime)

## What Is It?
A high performance bulk import tool for the open source [Alfresco Document
Management System](http://www.alfresco.org/).

"'High Performance', you say?"

Why yes.  Alfresco's built-in mechanisms for moving large amounts of content into the repository (the various [file-server protocols](http://docs.alfresco.com/5.0/concepts/protocols-about.html), the venerable [ACP mechanism](http://docs.alfresco.com/3.4/concepts/acp-files.html), the mind-bogglingly inefficient [CMIS standard](https://www.oasis-open.org/committees/cmis/) etc.) all suffer from a variety of limitations that make them a lot slower than the core Alfresco repository.  This tool cuts out virtually all of that nonsense, attempts to maximise "mechanical sympathy" (which, for Alfresco, basically means treating your database nicely), and makes one or two large and opinionated assumptions that allows it to be a lot faster than anything else out there.

In terms of benchmarks, the old v1.x versions of the tool have regularly demonstrated sustained ingestion rates of over 500 documents per second in production environments, and in testing, the v2.x version has been shown to be up to 4X faster than 1.x (in specific circumstances, notably for streaming imports).

## Build
Requires JDK 17 and Maven 3.8+:

```bash
mvn -B clean verify
```

The AMP is produced at:

* `amp/target/alfresco-bulk-import-4.0.0.amp`
* `contrib/sources/sample-source/target/sample-bulk-import-source-4.0.0.amp` (optional sample source)

## Installation (AMP)
Install into the Alfresco repository WAR with the Module Management Tool:

```bash
java -jar $TOMCAT_HOME/webapps/alfresco/WEB-INF/lib/alfresco-mmt*.jar \
  install amp/target/alfresco-bulk-import-*.amp \
  $TOMCAT_HOME/webapps/alfresco.war
```

For Docker-based deployments, apply the AMP in a custom image build (for example via
`Dockerfile` + `alfresco-mmt.jar install ... /usr/local/tomcat/webapps/alfresco.war`)
before starting the container.

After restart, open the UI at `/alfresco/s/bulk/import` (admin user).

## Preserving Node UUIDs
By default, imported nodes get new UUIDs. To keep the original NodeRef UUID (ACP-style
`CREATE_NEW_WITH_UUID`):

1. Ensure each item's metadata includes `sys:node-uuid` (alfresco-bulk-export already exports this).
2. On the import UI, enable **Preserve Node UUIDs**, or pass `preserveNodeUuids=true` to the initiate web script / repository action parameters.

Notes:

* Only applies to **newly created** nodes. Existing nodes matched by name are not retargeted by UUID.
* The destination store must not already contain the same UUID, or creation fails with a clear error.
* Associations that reference other imported NodeRefs will only resolve if those targets were also imported with preserved UUIDs.

## Content metadata and ACS restrictions
ACS blocks setting `d:content` properties through `NodeService#addProperties` for most callers
(`ContentPropertyRestrictionInterceptor`). Metadata produced by bulk-export often includes a
string `cm:content` entry; the importer **skips** those string content properties and streams
file bytes via `ContentService` instead.

For in-place imports that need to set `ContentData` via `NodeService`, the module whitelists
`BatchImporterImpl` through `contentPropertyRestrictions.whitelist` in its
`alfresco-global.properties` fragment.

## Date formats in metadata
Map-based metadata loaders accept ISO-8601 dates and also legacy values commonly emitted by
alfresco-bulk-export:

* `yyyy-MM-dd HH:mm:ss`
* `yyyy-MM-dd`
* the keyword `NOW`

## Documentation
 * [Changelog](CHANGELOG.md)
 * [Installation](https://github.com/pmonks/alfresco-bulk-import/wiki/Installation) (upstream wiki)
 * [Usage](https://github.com/pmonks/alfresco-bulk-import/wiki/Usage) (upstream wiki)
 * [Troubleshooting Tips](https://github.com/pmonks/alfresco-bulk-import/wiki/Troubleshooting) (upstream wiki)
 * [FAQ](https://github.com/pmonks/alfresco-bulk-import/wiki/FAQ) (upstream wiki)
 * [All Documentation](https://github.com/pmonks/alfresco-bulk-import/wiki/Home) (upstream wiki)

## Resources
 * [Releases](https://github.com/dgcloud/alfresco-bulk-import/releases)
 * [Mailing List](https://groups.google.com/forum/#!forum/alfresco-bulk-filesystem-import)
 * [Known Issues](https://github.com/dgcloud/alfresco-bulk-import/labels/bug)

Older resources (less relevant for v2.0+):
 * [Upstream project (pmonks)](https://github.com/pmonks/alfresco-bulk-import)
 * [Project site for v1.x](https://github.com/pmonks/alfresco-bulk-filesystem-import)
 * [Alfresco DevCon 2011 presentation](http://www.slideshare.net/alfresco/taking-your-bulk-content-ingestions-to-the-next-level)
 * [Design overview from 2009](http://blogs.alfresco.com/wp/pmonks/2009/10/22/bulk-import-from-a-filesystem/)

## What's New?
### 4.0.0
* Targets **Alfresco Content Services 25.3+** and **Java 17**
* AMP packaging via Maven Assembly + Alfresco SDK 4.12; Log4j2; updated jQuery / jQuery UI; GitHub Actions CI
* Legacy date parsing for bulk-export metadata (`yyyy-MM-dd HH:mm:ss`, `yyyy-MM-dd`, `NOW`)
* Honours ACS `ContentPropertyRestrictionInterceptor` (skip string `cm:content` in metadata; whitelist for in-place `ContentData`)
* Optional **Preserve Node UUIDs** (`preserveNodeUuids` / `sys:node-uuid`)

See also [CHANGELOG.md](CHANGELOG.md) and the [commit log](https://github.com/dgcloud/alfresco-bulk-import/commits/master).

## Contributing
Please see [Contributing](https://github.com/dgcloud/alfresco-bulk-import/blob/master/.github/CONTRIBUTING.md).

## Attributions
 * [Contributors list](https://github.com/dgcloud/alfresco-bulk-import/blob/master/CONTRIBUTORS.md)
 * Icon adapted from [Appzgear](http://www.flaticon.com/free-icon/arrow-pointing-down-a-container_26007) on [www.flaticon.com](http://www.flaticon.com/).
 * [Contributing](https://github.com/dgcloud/alfresco-bulk-import/blob/master/.github/CONTRIBUTING.md) file heavily inspired by the [Atom](https://github.com/atom/atom/blob/master/CONTRIBUTING.md) project.

## Commercial Support
**This extension is not supported by [Alfresco Software Inc.](http://www.alfresco.com/)**,
although a fork of an early, pre-release version of this tool has been included in Alfresco
Enterprise since v4.0, and has (at times) been supported by [Alfresco support](http://support.alfresco.com).

Please note that the embedded fork has never been rebased against upstream, meaning that it
is ancient - equivalent to v1.0-RC1 (circa mid-2010).  It also introduced a number of serious
bugs (e.g. incorrect "source striping" algorithm, no support for Alfresco clusters) that the
original edition never had.  The embedded fork has also been independently measured to be
around 25% slower than the original edition available here.

**tl;dr: use of the embedded fork is STRONGLY discouraged!**

## License
Copyright Peter Monks 2007. Licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html).
