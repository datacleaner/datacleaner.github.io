---
layout: post
title: "DataCleaner 5.10.2 released"
subtitle: "Security dependency updates, plus the DuckDB fix from 5.10.1"
date: 2026-12-14 19:25:00 +0100
categories: release
---

Hello DataCleaner community! DataCleaner version 5.10.2 is now available.

This is a maintenance release focused on keeping the bundled dependencies
secure. It includes the following upgrades:

* Guava 32.1.3-jre to 33.7.2-jre, fixing [CVE-2026-102554](https://www.cve.org/CVERecord?id=CVE-2026-102554)
  (excessive memory allocation when deserializing `MapMaker`, `CompactHashMap`
  and `CompactHashSet` payloads)
* Jackson (core and databind) 2.18.6 to 2.18.11, with fixes for
  [CVE-2026-89425](https://www.cve.org/CVERecord?id=CVE-2026-89425),
  [CVE-2026-91776](https://www.cve.org/CVERecord?id=CVE-2026-91776) and
  [CVE-2026-91777](https://www.cve.org/CVERecord?id=CVE-2026-91777)
* FreeMarker 2.3.34 to 2.3.35, a maintenance release with no
  incompatible improvements for DataCleaner

There are no API, job-file or configuration changes, so this release is a
drop-in upgrade from 5.10.0.

Version 5.10.1 is also part of this update if you have not picked it up yet.
It upgrades the DuckDB JDBC driver to 2.0.0.1 and MetaModel to 5.5.4, which
fixes DuckDB schema exploration. The 2.x driver reports user tables with the
standard JDBC type name `TABLE` where the 1.x driver reported `BASE TABLE`,
so the driver and MetaModel had to move together - with a mismatched pair, a
DuckDB datastore would show no tables at all.

You can get DataCleaner version 5.10.2 on the [Downloads page](/downloads),
and see the full [release notes](https://github.com/datacleaner/DataCleaner/releases/tag/DataCleaner-5.10.2)
on GitHub.
