# MyGuard Labs · nginx modules and Linux infrastructure security

We build open-source nginx and Angie modules, mail security tools and OWASP
Core Rule Set plugins. Our [Debian and Ubuntu APT repository][apt] ships
HTTP/3 builds of nginx and Angie, dynamic modules and packages for Rspamd,
Dovecot, ClamAV and ModSecurity. The lab coat is optional. Run `nginx -t`
before the reload.

## Install nginx and Angie modules

Start with the [nginx packages][nginx-packages] or
[Angie packages][angie-packages]. The [module directive reference][directives]
shows what to put in the config. Send packaging bugs to the
[APT package tracker][package-issues].

### TLS, caching and compression

- [nginx-autocert-module] obtains and renews TLS certificates via ACME.
- [nginx-cache-turbo-module] caches pages in shared memory and serves stale
  responses while it refreshes the cache.
- [nginx-strip-filter-module] minifies HTML, CSS, JavaScript and JSON response
  bodies.
- [nginx-zstd-module] adds Zstandard response compression.
- [nginx-filter-zlibng2-module] adds gzip compression using zlib-ng 2.x.
- [nginx-autocompress-module] selects response compression using content and
  resource signals.

### Request filtering and module development

- [nginx-error-abuse-module] rate-limits clients that keep racking up errors.
  The 404s have had enough.
- [nginx-http-shield-module] filters requests that match common legacy exploit
  signatures.
- [nginx-http-sentinel-module] experiments with client reputation, JA4+
  fingerprinting and scraper throttling.
- [nginx-rust-waf] is a planned nginx module for running OWASP CRS in Rust.
- [nginx-module-testkit] runs functional and leak tests against nginx and Angie.
  [nginx-skeleton-module] gives a new dynamic module somewhere to start.

## Mail security and mailbox administration

- [Mailstrix] unwraps nested attachments and scans them with YARA. If an Office
  file turns up inside an archive inside another archive, the owl keeps digging.
- [Gozer] runs DCC, Razor and Pyzor behind one HTTP service. Its Go clients are
  [gdcc] for DCC, [gazor] for Razor 2 and [gyzor] for Pyzor.
- [rspamd-dcc-razor-pyzor] connects the three services to Rspamd.
  [rspamd-olefy] fronts VBA macro scanning, and [rspamd-kam-rules] converts
  SpamAssassin KAM rules for Rspamd.
- [ViMbAdmin] is a modernised PHP panel for Postfix and Dovecot virtual domains,
  mailboxes and aliases.

## OWASP CRS plugins for WordPress, ViMbAdmin and Vaultwarden

The [WordPress hardening plugin][wordpress-hardening-plugin], [ViMbAdmin CRS
plugin][vimbadmin-crs-plugin] and [Vaultwarden CRS plugin][vaultwarden-crs-plugin]
handle application-specific rules and exclusions for the [OWASP Core Rule Set][crs].
A login form should survive its own firewall.

## Static analysis, containers and the parts drawer

- [ast-grep-essentials] contains static analysis rules for security and
  correctness, with regression cases.
- [dockerized] has the Docker build and stack recipes. Find the images on
  [Docker Hub][docker-hub].
- [build_psol] is the archived PageSpeed Optimization Library build tooling.

[Browse MyGuard Labs repositories][org-repos], visit
[Thijs Eilander's sysadmin bench][personal], or find the package feeds, images
and project links in the [MyGuard project directory][directory].

[angie-packages]: https://deb.myguard.nl/angie-modules-optimized-extended/
[apt]: https://deb.myguard.nl/
[ast-grep-essentials]: https://github.com/myguard-labs/ast-grep-essentials
[build_psol]: https://github.com/myguard-labs/build_psol
[crs]: https://coreruleset.org/
[directory]: https://deb.myguard.nl/where-to-find-us/
[directives]: https://deb.myguard.nl/nginx/modules-synopsis/
[docker-hub]: https://hub.docker.com/u/eilandert
[dockerized]: https://github.com/myguard-labs/dockerized
[gazor]: https://github.com/myguard-labs/gazor
[gdcc]: https://github.com/myguard-labs/gdcc
[Gozer]: https://github.com/myguard-labs/gozer
[gyzor]: https://github.com/myguard-labs/gyzor
[Mailstrix]: https://github.com/myguard-labs/mailstrix
[nginx-autocert-module]: https://github.com/myguard-labs/nginx-autocert-module
[nginx-autocompress-module]: https://github.com/myguard-labs/nginx-autocompress-module
[nginx-cache-turbo-module]: https://github.com/myguard-labs/nginx-cache-turbo-module
[nginx-error-abuse-module]: https://github.com/myguard-labs/nginx-error-abuse-module
[nginx-filter-zlibng2-module]: https://github.com/myguard-labs/nginx-filter-zlibng2-module
[nginx-http-sentinel-module]: https://github.com/myguard-labs/nginx-http-sentinel-module
[nginx-http-shield-module]: https://github.com/myguard-labs/nginx-http-shield-module
[nginx-module-testkit]: https://github.com/myguard-labs/nginx-module-testkit
[nginx-packages]: https://deb.myguard.nl/nginx-modules/
[nginx-rust-waf]: https://github.com/myguard-labs/nginx-rust-waf
[nginx-skeleton-module]: https://github.com/myguard-labs/nginx-skeleton-module
[nginx-strip-filter-module]: https://github.com/myguard-labs/nginx-strip-filter-module
[nginx-zstd-module]: https://github.com/myguard-labs/nginx-zstd-module
[org-repos]: https://github.com/orgs/myguard-labs/repositories
[package-issues]: https://github.com/myguard-labs/deb.myguard.nl/issues
[personal]: https://github.com/eilandert
[rspamd-dcc-razor-pyzor]: https://github.com/myguard-labs/rspamd-dcc-razor-pyzor
[rspamd-kam-rules]: https://github.com/myguard-labs/rspamd-kam-rules
[rspamd-olefy]: https://github.com/myguard-labs/rspamd-olefy
[vaultwarden-crs-plugin]: https://github.com/myguard-labs/vaultwarden-crs-plugin
[ViMbAdmin]: https://github.com/myguard-labs/ViMbAdmin
[vimbadmin-crs-plugin]: https://github.com/myguard-labs/vimbadmin-crs-plugin
[wordpress-hardening-plugin]: https://github.com/myguard-labs/wordpress-hardening-plugin
