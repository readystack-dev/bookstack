# GENERATED L-009 hermetic PHP build on Ubuntu's own packages (--network=none, SBOM+SLSA-attestation-producing).
# Pinned ubuntu:24.04; vendored app source + the deb closure (Ubuntu's PHP 8.3, its extensions, Apache, runtime debs).
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb
ENV DEBIAN_FRONTEND=noninteractive APACHE_RUN_USER=bookstack APACHE_RUN_GROUP=bookstack APACHE_DOCUMENT_ROOT=/app/public APP_ENV=production APP_DEBUG=false DB_CONNECTION=mysql DB_PORT=3306 CACHE_DRIVER=file SESSION_DRIVER=file
RUN --mount=type=bind,source=vendored/debs,target=/tmp/debs \
    set --; for f in /tmp/debs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; } && \
    rm -rf /var/lib/apt/lists/* \
           /var/log/dpkg.log /var/log/alternatives.log /var/log/apt /var/cache/ldconfig/aux-cache /var/cache/fontconfig
# Apache + PHP set up as the official php:apache image sets them up (the image this product's Debian releases
# ran on), so the product's scaffold, post_copy_run and entrypoint behave as they did there.
COPY readystack-php.ini /etc/php/8.3/apache2/php.ini
COPY readystack-php.ini /etc/php/8.3/cli/php.ini
COPY readystack-mod-php.conf /etc/apache2/mods-available/php8.3.conf
COPY readystack-php.conf /etc/apache2/conf-available/readystack-php.conf
COPY apache2-foreground /usr/local/bin/apache2-foreground
RUN chmod 0755 /usr/local/bin/apache2-foreground && \
    sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' /etc/apache2/envvars && \
    a2dismod -q mpm_event && a2enmod -q mpm_prefork && a2enconf -q readystack-php && \
    rm -rf /var/www/html && mkdir -p /var/www/html && chown www-data:www-data /var/www/html && chmod 1777 /var/www/html && \
    for d in /var/lock/apache2 /var/run/apache2 /var/log/apache2 /var/run/apache2/socks; do \
      rm -rf "$d" && mkdir -p "$d" && chown www-data:www-data "$d" && chmod 1777 "$d"; \
    done && \
    ln -sfT /dev/stderr /var/log/apache2/error.log && \
    ln -sfT /dev/stdout /var/log/apache2/access.log && \
    ln -sfT /dev/stdout /var/log/apache2/other_vhosts_access.log && \
    chown -R --no-dereference www-data:www-data /var/log/apache2
# Every module the product needs is loaded by the Apache AND the CLI configuration (the CLI binary reads
# each SAPI's php.ini + conf.d), or the build stops here instead of the product failing at start.
RUN for sapi in apache2 cli; do \
      PHP_INI_SCAN_DIR=/etc/php/8.3/$sapi/conf.d php -c /etc/php/8.3/$sapi/php.ini -r '$m = array_map("strtolower", array_merge(get_loaded_extensions(), get_loaded_extensions(true))); $x = array_diff(array_slice($argv, 1), $m); if ($x) { fwrite(STDERR, "missing PHP extensions: " . implode(", ", $x) . "\n"); exit(1); }' "gd" "ldap" "zip" "pdo_mysql" "zend opcache" "curl" "dom" "fileinfo" "mbstring" "xml" || { echo "for the $sapi configuration"; exit 1; }; \
    done
ARG SOURCE_DATE_EPOCH=1797906374
RUN (getent passwd bookstack >/dev/null 2>&1 || (groupadd -r bookstack && useradd -r -g bookstack -d /app bookstack)) && \
    mkdir -p /app/storage /app/storage/framework/cache /app/storage/framework/sessions /app/storage/framework/views /app/storage/logs /app/storage/uploads /app/storage/app /app/public/uploads /app/bootstrap/cache /var/run/apache2 /var/lock/apache2 /var/log/apache2 && \
    : "${SOURCE_DATE_EPOCH:?SOURCE_DATE_EPOCH must be set for a reproducible build}" && \
    sed -ri "s/^([^:]*:[^:]*):[0-9]*:/\1:$((SOURCE_DATE_EPOCH/86400)):/" /etc/shadow && \
    rm -f /etc/passwd- /etc/shadow- /etc/group- /etc/gshadow-
COPY vendored/bookstack-src/app /app/app
COPY vendored/bookstack-src/bootstrap /app/bootstrap
COPY vendored/bookstack-src/database /app/database
COPY vendored/bookstack-src/lang /app/lang
COPY vendored/bookstack-src/public /app/public
COPY vendored/bookstack-src/resources /app/resources
COPY vendored/bookstack-src/routes /app/routes
COPY vendored/bookstack-src/storage /app/storage
COPY vendored/bookstack-src/vendor /app/vendor
COPY vendored/bookstack-src/artisan /app/artisan
COPY vendored/bookstack-src/composer.json /app/composer.json
COPY vendored/bookstack-src/composer.lock /app/composer.lock
COPY vendored/bookstack-src/version /app/version
COPY bookstack-vhost.conf /etc/apache2/sites-available/000-default.conf
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
COPY readystack-default-admin.php /usr/local/bin/readystack-default-admin.php
RUN chmod 0755 /usr/local/bin/docker-entrypoint.sh
RUN sed -ri 's/^Listen 80$/Listen 8080/' /etc/apache2/ports.conf && a2enmod rewrite
RUN chown -R bookstack:bookstack /app/storage /app/storage/framework/cache /app/storage/framework/sessions /app/storage/framework/views /app/storage/logs /app/storage/uploads /app/storage/app /app/public/uploads /app/bootstrap/cache /var/run/apache2 /var/lock/apache2 /var/log/apache2
LABEL org.opencontainers.image.title="BookStack"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/bookstack"
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.version="v26.09.3-CE-ubuntu24.04-r12"
LABEL org.opencontainers.image.description="BookStack — a self-hosted, MIT-licensed documentation / wiki platform (Laravel/PHP)."
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
LABEL org.opencontainers.image.revision="bf680915b6dbaf93eee5234ec72dc33bc5abafbf"
LABEL readystack.upstream.source="https://github.com/BookStackApp/BookStack"
LABEL org.opencontainers.image.url="https://readystack.dev/products/bookstack"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/bookstack#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
LABEL readystack.upstream.vendor="BookStackApp"
HEALTHCHECK --interval=5s --timeout=120s --start-period=60s \
  CMD curl -fsS -o /dev/null -w '%{http_code}' http://127.0.0.1:8080/status || exit 1
USER bookstack
EXPOSE 8080
WORKDIR /app
STOPSIGNAL SIGWINCH
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
