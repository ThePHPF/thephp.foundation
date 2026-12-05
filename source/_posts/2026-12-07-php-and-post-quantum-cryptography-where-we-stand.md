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
On December 2, the NSA published an [advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) that made the move to post-quantum cryptography (PQC) much more urgent. CISA and [several large technology companies](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) backed it. Other language ecosystems, such as [Rust](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/) and [Python](https://pyfound.blogspot.com/2026/11/psf-security-roadmap-2027.html), have begun to publish where they stand. PHP runs a large part of the web, so it is only fair that we are asked the same question.

The PHP Foundation knows how much this matters and treats it as a priority. This post is a short status update.

## Where things stand today

On every currently supported PHP version, outgoing TLS connections through streams and the cURL extension negotiate the hybrid post-quantum group X25519MLKEM768, as long as PHP and libcurl are built against OpenSSL 3.5 or later. You do not have to change any PHP code for this. The cURL extension can select the group, while PHP's own TLS streams leave that choice to the OpenSSL configuration. Neither can yet report which group was negotiated.

For key encapsulation, PHP 8.6 adds X-Wing and ML-KEM-768 to the Sodium extension. You only get them when PHP is built against libsodium 1.0.22 or later, so builds linked against an older libsodium do not have them. The OpenSSL extension has no key encapsulation API yet.

Support for post-quantum signatures is partial. With the OpenSSL extension on PHP 8.4 and later, and OpenSSL 3.5 or later, you can load ML-DSA and SLH-DSA keys and use them to sign and verify. You cannot generate such keys from PHP yet, inspecting them returns only basic details, and the support that exists is harder to find than it should be.

Signatures on PHP releases, on PHAR archives, and in the tooling around PHP still use classical algorithms throughout. Changing them depends on standards and tools outside PHP and on formats with a long installed base, so this is where lead times are longest.

As for php.net itself, the websites served through the project's CDN, including the download hosts, negotiate hybrid key exchange.

## What happens next

We have a first inventory of where PHP and its core tooling rely on asymmetric cryptography. We will order the work by how long a change takes to reach users, as we cannot accurately predict when today's algorithms will break. A more detailed post will follow soon. It will cover the language and its bundled extensions, the release process and project infrastructure, the tooling ecosystem, and guidance for people who build and operate PHP applications.
