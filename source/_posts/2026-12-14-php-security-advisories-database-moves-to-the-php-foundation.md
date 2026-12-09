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

The PHP Security Advisories Database has moved from `FriendsOfPHP/security-advisories` to [`thephpf/security-advisories`](https://github.com/thephpf/security-advisories), and the PHP Foundation's [Ecosystem Security Team](https://thephp.foundation/blog/2026/05/18/announcing-ecosystem-security-team/) is now formally responsible for maintaining it.

If you use the database or contribute to it, you do not have to do anything.
The existing maintainers stay, pull requests work as before, the data remains in the public domain, and GitHub redirects the old URLs to the new location.

If you maintain a PHP project, send a pull request to the database after every security release.
It reaches Composer sooner than an advisory that waits in GitHub's review queue, and this year that has been a difference of weeks for many advisories.

## Every Composer user already relies on it

If you have ever run `composer audit`, you have used this database, probably without knowing it.
It is a Git repository of small YAML files.
Each file describes one vulnerability in one Composer package: which versions are affected and where the project's own announcement can be found.
Today it holds 2,182 entries for 472 packages.

A project's own announcement is the primary source of information about a vulnerability.
The database puts what tools need to know, the package and its affected versions, into one machine-readable place.

The most important of these tools is Packagist.org.
It imports the database alongside the GitHub Advisory Database, and where both describe the same vulnerability, it prefers the entry from this database.
From Packagist, the entries reach `composer audit` and Composer's dependency resolver, which since Composer 2.9 refuses by default to install versions with a known advisory.
GitHub [lists the database](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database) among the sources of its own Advisory Database.

Fabien Potencier [started the database in 2013](https://fabien.potencier.org/don-t-use-php-libraries-with-known-security-issues.html) as a SensioLabs initiative.
In 2014, he [moved it to the FriendsOfPHP organisation](https://fabien.potencier.org/the-php-security-advisories-database.html) and placed it in the public domain, because he did not want it to be controlled by himself or by SensioLabs.
“We need one centralized repository for all PHP libraries, but a distributed responsibility”, he wrote at the time.
The move to the PHP Foundation follows from that goal: the foundation is vendor-neutral and funded by the community.

## A pull request is the fast route into Composer

There are two ways for a security advisory to reach Composer.
A maintainer can publish a repository security advisory on GitHub, which GitHub reviews and adds to its Advisory Database.
The other way is a pull request to the PHP Security Advisories Database.

This year, the number of vulnerability reports has risen sharply across all of open source, which is the reason the Ecosystem Security Team exists.
GitHub has [written openly](https://github.blog/security/supply-chain-security/inside-the-advisory-database-and-what-happens-when-vulnerability-volume-breaks-records/) about what this volume did to its advisory pipeline: since mid-April, review times have stretched from days to several weeks for a substantial share of advisories.
Until an advisory has passed that review, Composer does not know about it.
`composer audit` stays quiet, and the dependency resolver keeps handing out the vulnerable versions.

A merged pull request to the PHP Security Advisories Database closes that gap.
Packagist [picks it up shortly after the merge](https://getcomposer.org/doc/02-libraries.md#registering-an-advisory-with-friendsofphp).

The same route corrects what Composer enforces when GitHub's data is wrong.
In April, I published [an advisory for PHPUnit](https://github.com/sebastianbergmann/phpunit/security/advisories/GHSA-qrr6-mg7r-m243) that named exactly two affected versions, 12.5.21 and 13.1.5.
GitHub's review turned them into ranges, and Composer refused to install any PHPUnit version below 12.5.22, including all of PHPUnit 11, which was never affected.
Nils Adermann and Jordi Boggiano, the maintainers of Composer and Packagist, told me that an entry in this database takes precedence over GitHub's.
I sent [a pull request](https://github.com/thephpf/security-advisories/pull/762) with the correct versions, Nils accepted it shortly afterwards, and once Packagist had imported it, PHPUnit 11 could be installed again.
[The Bouncer in the Dependency Resolver](https://phpunit.expert/articles/the-bouncer-in-the-dependency-resolver.html#a-real-world-example) has the full timeline.

The history of the repository shows that maintainers take this route now.
In 2024, 48 entries were added, and 34 in 2025.
In 2026, it has been more than 700 so far, about half of them in November.
Recent additions cover security releases of Symfony, TYPO3 extensions, and Filament.

A project that hosts its code on GitLab, Codeberg, or its own infrastructure, or that does not publish advisories through GitHub, has no other route into Composer's tooling.

## The address and the responsibility change, the workflow does not

The repository now lives at [`github.com/thephpf/security-advisories`](https://github.com/thephpf/security-advisories).
GitHub redirects the old address, including for `git clone`, `fetch`, and `push`.
You can update an existing clone like this:

```bash
git remote set-url origin https://github.com/thephpf/security-advisories.git
```

Responsibility for keeping the database maintained now lies with the Ecosystem Security Team.
The people who review and merge pull requests today continue to do so.
Reviewing an entry still involves manual steps.
The team will help automate them, so that a correct pull request is merged faster.

Everything else stays as it is.
You contribute by sending a pull request with a YAML file, as described in the repository's [README](https://github.com/thephpf/security-advisories#readme).
The data remains in the public domain.
Packagist.org, `composer audit`, `symfony check:security`, and other tools that build on the database keep working without any change on your side.

## Send a pull request after every security release

Send that pull request even if you have also published an advisory on GitHub: Composer does not see that advisory before GitHub has reviewed it.
Our guide [So You Received a Security Report. Now What?](https://thephp.foundation/blog/2026/08/19/so-you-received-a-security-report-now-what/) explains where this step fits into a coordinated release, and how to get the affected version ranges right.

If you get stuck, ask us:

- **Email:** [volker@thephp.foundation](mailto:volker@thephp.foundation)
- **Discord:** `#ecosystem-security` on the phpc community server ([invite](https://discord.com/invite/RYajXKxuuK))

## Thank you

We thank Fabien Potencier for starting the database, for giving it to the community in 2014, and for supporting this move, and the FriendsOfPHP organisation for hosting it for twelve years.
We also thank the maintainers who have reviewed and merged pull requests year after year, and the more than 200 people who have contributed entries.
