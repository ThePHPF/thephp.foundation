---
title: "PHP and Post-Quantum Cryptography: Where We Stand"
description: "A short status update on post-quantum cryptography in PHP, its bundled extensions, and the project's infrastructure"
layout: post
tags:
    - news
    - security
author:
  - the-php-foundation
published_at: 07 December 2026
---
Pressure to move to post-quantum cryptography (PQC) rose sharply with the [NSA's advisory of December 2](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), which CISA and [several large technology companies](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) backed. Other language ecosystems, such as [Rust](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/) and [Python](https://pyfound.blogspot.com/2026/11/psf-security-roadmap-2027.html), have begun to publish where they stand. PHP runs a large part of the web, so the same question is rightly being asked of us.

The PHP Foundation is aware of the relevance of this topic and treats it as a priority. This post is a short status update.

## Where things stand today

- **TLS key exchange:** On every currently supported PHP version, outgoing TLS connections through streams and the cURL extension negotiate the hybrid post-quantum group X25519MLKEM768 when PHP and libcurl are built against OpenSSL 3.5 or later. No change to PHP code is needed. The cURL extension can select the group but cannot yet report which one was negotiated. PHP's own TLS streams can do neither yet.
- **Key encapsulation:** PHP 8.6 adds X-Wing and ML-KEM-768 to the Sodium extension. They are available only when PHP is built against libsodium 1.0.22 or later; builds linked against an older libsodium, such as the one Debian 13 ships, do not have them. The OpenSSL extension has no key encapsulation API yet.
- **Signatures:** ML-DSA and SLH-DSA keys can be loaded, and used to sign and verify, with the OpenSSL extension on PHP 8.4 and later with OpenSSL 3.5 or later. Generating such keys from PHP is not yet possible, and the existing support is not as discoverable as it should be.
- **Release and package signing:** Signatures on PHP releases and in the tooling around PHP use classical algorithms throughout. Changing them depends on standards and tools outside PHP and on formats with a long installed base, so this is where lead times are longest.
- **php.net website:** The php.net websites served through the project's CDN, including the download hosts, negotiate hybrid key exchange.

## What happens next

We have a first inventory of where PHP and its core tooling rely on asymmetric cryptography. We will order the work by how long a change takes to reach users, as we cannot accurately predict when today's algorithms will break. A more detailed post will follow soon. It will cover the language and its bundled extensions, the release process and project infrastructure, the tooling ecosystem, and guidance for people who build and operate PHP applications.
