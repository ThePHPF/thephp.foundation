---
title: "The PHP Security Advisories Database Moves to the PHP Foundation"
description: "The community-maintained database behind composer audit is now hosted by the PHP Foundation and maintained together with its Ecosystem Security Team"
layout: post
tags:
    - security
    - SIGs
author:
  - sebastian-bergmann
published_at: 14 December 2026
---

The PHP Security Advisories Database has moved its GitHub repository from `FriendsOfPHP/security-advisories` to [`thephpf/security-advisories`](https://github.com/thephpf/security-advisories), and the PHP Foundation's [Ecosystem Security Team](https://thephp.foundation/blog/2026/05/18/announcing-ecosystem-security-team/) is now responsible for maintaining it.

If you use the database or contribute to it, you do not have to do anything.
The existing maintainers stay, pull requests work as before, the data remains in the public domain, and GitHub redirects the old URLs to the new location.

If you maintain a PHP project, what you have to do depends on where you publish your security advisories.

Composer gets its advisory data from Packagist.org.
Until recently, an advisory that was not in this database reached Packagist.org only through the GitHub Advisory Database.
GitHub reviews every advisory before adding it there, and since mid-April that review could take several weeks.

If you publish your advisories on GitHub, you do not need to wait for a manual review anymore: Packagist.org has been importing advisories directly from your repository since 10 December 2026.
If you publish them elsewhere, they still enter GitHub's database only as a CVE, and only after the manual review.
A pull request to the PHP Security Advisories Database is how your advisory reaches Composer without the wait.
And wherever you publish, a pull request is how advisory data that is wrong can be corrected.

## Every Composer user already relies on the advisory database

If you have ever run `composer audit`, you have used the PHP Security Advisories Database, probably without knowing it.
The database is a Git repository containing small YAML files.
Each file describes one vulnerability advisory in one Composer package: which versions are affected and where the project's own advisory can be found.
Today the database holds 2,182 entries for 472 packages.

A project's own advisory is the primary source of information about a vulnerability.
The database collects the data tools need to know into a machine-readable format.

The most important of the tools relying on the PHP Security Advisories Database is Packagist.org.
It imports the database alongside the repository security advisories that maintainers publish on GitHub and the GitHub Advisory Database, and where several of them describe the same vulnerability, it prefers the entry from this database.
Packagist's API provides the entries to `composer audit` and Composer's dependency resolver, which refuses to install versions with a known advisory by default since Composer 2.9.

Fabien Potencier [started the database in 2013](https://fabien.potencier.org/don-t-use-php-libraries-with-known-security-issues.html) as a SensioLabs initiative.
In 2014, he [moved it to the FriendsOfPHP organisation](https://fabien.potencier.org/the-php-security-advisories-database.html) and placed it in the public domain, because he did not want it to be controlled by himself or by SensioLabs.
“We need one centralized repository for all PHP libraries, but a distributed responsibility”, he wrote at the time.
The move to the PHP Foundation follows from that goal: the foundation is vendor-neutral and funded by the community.

## When a pull request is the route into Composer

For a package on Packagist.org, a security advisory reaches Composer from one of three sources.
The first is the PHP Security Advisories Database, which takes a pull request.
The second is the package's GitHub repository: since 10 December 2026, Packagist.org has imported repository security advisories as soon as the maintainer publishes them.
The third is the GitHub Advisory Database, which holds repository security advisories and CVEs published through other channels once GitHub has reviewed them.

Composer repositories other than Packagist.org can provide advisory data of their own for the packages they host, as Drupal's packages.drupal.org does.

This year, the number of vulnerability reports has risen sharply across all of open source, which is the reason the Ecosystem Security Team exists.
GitHub has [written openly](https://github.blog/security/supply-chain-security/inside-the-advisory-database-and-what-happens-when-vulnerability-volume-breaks-records/) about what this volume did to its advisory pipeline: since mid-April, review times have stretched from days to several weeks for a substantial share of advisories.
Before 10 December 2026, Composer did not know about an advisory before it had passed that review.
`composer audit` stayed quiet, and the dependency resolver kept handing out the vulnerable versions.

Maintainers used a pull request to this database to get around the queue.
In 2024, 48 entries were added, and 34 in 2025.
In 2026, it has been more than 700 so far, about half of them in November.
Recent additions cover security releases of Symfony, TYPO3 extensions, and Filament.

Packagist.org's direct import removes the queue for projects that publish repository security advisories on GitHub.
A pull request remains the route in two cases.

The first is a project that hosts its code on GitLab, Codeberg, or its own infrastructure, or that does not publish advisories through GitHub.
It can reach GitHub's database only through a CVE, which waits for GitHub's review.
For such a project, a pull request to this database is the only route that does not pass through that queue.

The second is advisory data that is wrong: a pull request to this database corrects what Composer enforces.
In April, I published [an advisory for PHPUnit](https://github.com/sebastianbergmann/phpunit/security/advisories/GHSA-qrr6-mg7r-m243) that named exactly two affected versions, 12.5.21 and 13.1.5.
GitHub's review erroneously turned them into ranges, and Composer refused to install any PHPUnit version below 12.5.22, including all of PHPUnit 11, which was never affected.
Nils Adermann and Jordi Boggiano, the maintainers of Composer and Packagist, told me that an entry in this database takes precedence over GitHub's.
I sent [a pull request](https://github.com/thephpf/security-advisories/pull/762) with the correct versions, Nils accepted it shortly afterwards, and once Packagist had imported it, PHPUnit 11 could be installed again.
[The Bouncer in the Dependency Resolver](https://phpunit.expert/articles/the-bouncer-in-the-dependency-resolver.html#a-real-world-example) has the full timeline of this incident.
Packagist.org now prefers a maintainer's own repository advisory over GitHub's reviewed version, and an entry in this database over both.

## What the move changes and what it does not

The repository now lives at [`github.com/thephpf/security-advisories`](https://github.com/thephpf/security-advisories).
GitHub redirects the old address, including for `git clone`, `fetch`, and `push`.
You can update an existing clone like this:

```bash
git remote set-url origin https://github.com/thephpf/security-advisories.git
```

Responsibility for keeping the database maintained now lies with the PHP Foundation's Ecosystem Security Team.
The people who have reviewed and merged pull requests in the last years continue to do so.
Reviewing an entry still involves manual steps.
The team will help automate them, so that a correct pull request is merged faster, and so the reviewers can keep up with the increased volume of reports.

Everything else stays as it is.
You contribute by sending a pull request with a YAML file, as described in the repository's [README](https://github.com/thephpf/security-advisories#readme).
The data remains in the public domain.
Packagist.org, `composer audit`, [`Roave/SecurityAdvisories`](https://github.com/Roave/SecurityAdvisories) and other tools that build on the database keep working without any change on your side.

## When to send a pull request

If you publish repository security advisories on GitHub, name the Composer ecosystem, the package name as it appears on Packagist.org, and an affected version range with an upper bound.
Packagist.org then imports the advisory without a pull request.
Send a pull request if your project does not publish advisories on GitHub, or if the data Composer enforces for a package is wrong.
Our guide [So You Received a Security Report. Now What?](https://thephp.foundation/blog/2026/08/19/so-you-received-a-security-report-now-what/) explains where this step fits into a coordinated release, and how to get the affected version ranges right.

If you get stuck, ask us:

- **Email:** [volker@thephp.foundation](mailto:volker@thephp.foundation)
- **Discord:** `#ecosystem-security` on the phpc community server ([invite](https://discord.com/invite/RYajXKxuuK))

## Thank you

We thank Fabien Potencier for starting the database, for giving it to the community in 2014, and for supporting this move, and the FriendsOfPHP organisation for hosting it for twelve years.
We also thank Christian Flothmann, Christophe Coevoet, Stephan Vock, and Nils Adermann who have reviewed and merged pull requests year after year, and the more than 200 people who have contributed entries.
