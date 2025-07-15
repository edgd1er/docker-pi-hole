# syntax=docker/dockerfile:1
ARG FTL_SOURCE=remote
ARG TARGETPLATFORM
ARG WEB_BRANCH="development"
ARG CORE_BRANCH="development"
ARG FTL_BRANCH="development"
ARG PIHOLE_DOCKER_TAG="dev-localbuild"
ARG PADD_BRANCH="development"

ARG CORE_FORK="pi-hole"
ARG WEB_FORK="pi-hole"
ARG PADD_FORK="pi-hole"

ARG PIHOLE_UID=1000
ARG PIHOLE_GID=1000

# Pull Stable images
ARG ALPINE_VERSION=3.25
FROM alpine:${ALPINE_VERSION} AS base

ENV DNSMASQ_USER=pihole
ENV FTL_CMD=no-daemon
ENV TZ=Europe/Paris

RUN apk add --no-cache \
    bash \
    bash-completion \
    bind-tools \
    binutils \
    coreutils \
    curl \
    git \
    # Install grep to avoid issues in pihole -w/b with the default busybox grep
    grep \
    iproute2 \
    jq \
    libcap \
    logrotate \
    ncurses \
    procps-ng \
    psmisc \
    setpriv \
    shadow \
    tini \
    tzdata \
    unzip \
    wget

FROM base AS ph

ARG TARGETPLATFORM
ARG WEB_BRANCH
ARG CORE_BRANCH
ARG FTL_BRANCH
ARG PIHOLE_DOCKER_TAG
ARG PADD_BRANCH

ARG CORE_FORK="pi-hole"
ARG WEB_FORK="pi-hole"
ARG PADD_FORK="pi-hole"

ARG PIHOLE_UID
ARG PIHOLE_GID

ENV DNSMASQ_USER=pihole
ENV FTL_CMD=no-daemon
ENV TZ=Europe/Paris

# For nightly images, we install gdb and screen for ease of debugging (this is
# not included in the default image to keep it small), and also prepare the
# system for a core dump. Furthermore, we already add the required signal
# instructions to the gdb config file
RUN if [ "${PIHOLE_DOCKER_TAG}" = "nightly" ]; then \
    apk add --no-cache gdb screen && \
    echo "ulimit -c unlimited" >> /etc/profile && \
    echo "handle SIGHUP nostop SIGPIPE nostop SIGTERM nostop SIG32 nostop SIG33 nostop SIG34 nostop SIG35 nostop SIG36 nostop SIG37 nostop SIG38 nostop SIG39 nostop SIG40 nostop SIG41 nostop" > /root/.gdbinit; \
    fi

# download a the main repos from github
# if the branch is master we clone the latest tag as sometimes the master branch contains meta changes that have not been tagged
# (we need to create a new "master" branch to avoid the "detached HEAD" state for the version check to work correctly)

RUN clone_repo() { \
        FORK="$1"; \
        REPO="$2"; \
        BRANCH="$3"; \
        DEST="$4"; \
        CLONE_BRANCH="$BRANCH"; \
        if [ "$BRANCH" = "master" ]; then \
            CLONE_BRANCH=$(curl -fsSL "https://api.github.com/repos/${FORK}/${REPO}/releases/latest" | jq -r .tag_name); \
            if [ -z "$CLONE_BRANCH" ] || [ "$CLONE_BRANCH" = "null" ]; then \
                echo "Failed to resolve latest release tag for ${FORK}/${REPO}"; \
                exit 1; \
            fi; \
        fi; \
        echo "cloning $CLONE_BRANCH of https://github.com/${FORK}/${REPO}.git" ; \
        git clone --branch "$CLONE_BRANCH" --single-branch --depth 1 "https://github.com/${FORK}/${REPO}.git" "$DEST"; \
        cd "$DEST"; \
        if [ "$BRANCH" = "master" ]; then git checkout -b master; fi; \
    }; \
    clone_repo "${WEB_FORK}" "web" "${WEB_BRANCH}" "/var/www/html/admin"; \
    clone_repo "${CORE_FORK}" "pi-hole" "${CORE_BRANCH}" "/etc/.pihole"


RUN cd /etc/.pihole && \
    install -Dm755 -d /opt/pihole && \
    install -Dm755 -t /opt/pihole gravity.sh && \
    install -Dm755 -t /opt/pihole ./advanced/Scripts/*.sh && \
    install -Dm755 -t /opt/pihole ./advanced/Scripts/COL_TABLE && \
    install -Dm755 -d /etc/pihole && \
    install -Dm755 -d /var/log/pihole && \
    install -Dm755 -d /var/lib/logrotate && \
    install -Dm755 -t /usr/local/bin pihole && \
    # new bash completion \
    if [[ -f ./advanced/bash-completion/pihole.bash  ]]; then \
    install -Dm644 ./advanced/bash-completion/pihole.bash /etc/bash_completion.d/pihole && \
    install -Dm644 ./advanced/bash-completion/pihole-ftl.bash /etc/bash_completion.d/pihole-FTL; else \
    # legacy bash completion \
    install -Dm644 ./advanced/bash-completion/pihole /etc/bash_completion.d/pihole;fi && \
    install -T -m 0755 ./advanced/Templates/pihole-FTL-prestart.sh /opt/pihole/pihole-FTL-prestart.sh && \
    install -T -m 0755 ./advanced/Templates/pihole-FTL-poststop.sh /opt/pihole/pihole-FTL-poststop.sh && \
    install -T -m 644 ./advanced/Templates/logrotate /etc/logrotate.d/pihole && \
    addgroup -S pihole -g ${PIHOLE_GID} && adduser --shell /bin/bash -S pihole -G pihole -u ${PIHOLE_UID} && \
    echo "${PIHOLE_DOCKER_TAG}" > /pihole.docker.tag && \
    sed -i "s#/root:/bin/ash#/root:/bin/bash#" /etc/passwd && \
    sed -E -i "s/( unset DOCKER_TAG)/true #\1/" /opt/pihole/updatecheck.sh && \
    sed -i 's/# "${PIHOLE_COMMAND}" status/"${PIHOLE_COMMAND}" status/' /opt/pihole/gravity.sh && \
    sed -i 's#/var/log/pihole/pihole.log {#/var/log/pihole/pihole_flush.log\n/var/log/pihole/pihole.log {#' /etc/logrotate.d/pihole && \
    sed -i -E '/service pihole-FTL (start|restart|stop)/d' /opt/pihole/piholeLogFlush.sh && \
    echo -e "alias padd='port=\${FTLCONF_webserver_port%%,*} padd --port \${port:-8080}  --secret \${FTLCONF_webserver_api_password}'" >>/root/.bashrc && \
    echo -e "alias addvim='apk add --no-cache vim '" >>/root/.bashrc && \
    echo -e "alias modalias='vi /root/.bashrc'" >>/root/.bashrc && \
    echo -e "alias salias='source /root/.bashrc'" >>/root/.bashrc && \
    echo -e "alias ll='ls -alh'" >>/root/.bashrc
#    && touch /etc/pihole/versions && cat /etc/pihole/versions
#    echo -e "\npihole ALL=(ALL) NOPASSWD:PIHOLE" >> /etc/sudoers.d/99_sudo_pihole && \
#     echo "Cmnd_Alias PIHOLE = /usr/local/bin/padd, /bin/bash pihole *, /bin/bash /usr/local/bin/pihole *, /usr/bin/killall --signal 15 start.sh" > /etc/sudoers.d/99_sudo_pihole && \

# Add PADD to the container, too.
ADD --link --chmod=0755 https://raw.githubusercontent.com/${PADD_FORK}/PADD/${PADD_BRANCH}/padd.sh /usr/local/bin/padd
# ADD macvendor
ADD --link --chown=${PIHOLE_UID}:${PIHOLE_GID} --chmod=555 https://ftl.pi-hole.net/macvendor.db /macvendor.db
# Add crons
COPY --chmod=0640 crontab.txt /crontab.txt

# updatecheck.sh hands over to the unprivileged "pihole" user when started as
# root (GHSA-xch2-4qxw-g5vj). git refuses to read the root-owned repos above as
# another user ("dubious ownership"), which would make `pihole -v` show N/A for
# the local Core/Web versions, so trust them system-wide. The image is built
# as root and the paths are fixed, so no validation of the paths is needed here.
RUN git config --system --add safe.directory /etc/.pihole && \
    git config --system --add safe.directory /var/www/html/admin && \
    chmod a+r /etc/gitconfig

COPY --chmod=0755 bash_functions.sh /usr/bin/bash_functions.sh
COPY --chmod=0755 prefix-time.sh /usr/bin/prefix-time.sh
COPY --chmod=0755 start.sh /usr/bin/start.sh

# For nightly images, we install gdb and screen for ease of debugging (this is
# not included in the default image to keep it small), and also prepare the
# system for a core dump. Furthermore, we already add the required signal
# instructions to the gdb config file
RUN if [ "${PIHOLE_DOCKER_TAG}" = "nightly" ]; then \
    apk add --no-cache gdb screen && \
    echo "ulimit -c unlimited" >> /etc/profile && \
    echo "handle SIGHUP nostop SIGPIPE nostop SIGTERM nostop SIG32 nostop SIG33 nostop SIG34 nostop SIG35 nostop SIG36 nostop SIG37 nostop SIG38 nostop SIG39 nostop SIG40 nostop SIG41 nostop" > /root/.gdbinit; \
    fi

EXPOSE 53 53/udp
EXPOSE 67/udp
EXPOSE 80
EXPOSE 123/udp
EXPOSE 443 443/udp
EXPOSE 853 853/udp

## Buildkit can do some fancy stuff and we can use it to either download FTL from ftl.pi-hole.net or use a local copy

FROM ph AS remote-ftl-install
# Default stage if FTL_SOURCE is not explicitly set to "local"
# Download the latest version of pihole-FTL for the correct architecture
RUN if   [ "$TARGETPLATFORM" = "linux/amd64" ];    then FTLARCH=amd64; \
    elif [ "$TARGETPLATFORM" = "linux/386" ];      then FTLARCH=386; \
    elif [ "$TARGETPLATFORM" = "linux/arm/v6" ];   then FTLARCH=armv6; \
    elif [ "$TARGETPLATFORM" = "linux/arm/v7" ];   then FTLARCH=armv7; \
    # Note for the future, "linux/arm6/v8" is not a valid value for TARGETPLATFORM, despite the CI platform name being that.
    elif [ "$TARGETPLATFORM" = "linux/arm64" ];    then FTLARCH=arm64; \
    elif [ "$TARGETPLATFORM" = "linux/riscv64" ];  then FTLARCH=riscv64; \
    else FTLARCH=amd64; fi \
    && echo "Arch: ${TARGETPLATFORM}, FTLARCH: ${FTLARCH}" \
    && if [ "${FTL_BRANCH}" = "master" ]; then URL="https://github.com/pi-hole/ftl/releases/latest/download"; else URL="https://ftl.pi-hole.net/${FTL_BRANCH}"; fi \
    && curl -fsSL "${URL}/pihole-FTL-${FTLARCH}" -o /usr/bin/pihole-FTL \
    && chmod +x /usr/bin/pihole-FTL \
    && readelf -h /usr/bin/pihole-FTL || (echo "Error with downloaded FTL binary" && exit 1) \
    && /usr/bin/pihole-FTL  -vv

FROM ph AS local-ftl-install
# pihole-FTL must be built from source and copied to the src directory first!
COPY --chmod=0755 pihole-FTL /usr/bin/pihole-FTL
RUN  readelf -h /usr/bin/pihole-FTL || (echo "Error with local FTL binary" && exit 1)

# Use the appropriate FTL Install stage based on the FTL_SOURCE build-arg
FROM ${FTL_SOURCE}-ftl-install AS final

# With dns.port = 0 the DNS server is disabled, only check that FTL is running
HEALTHCHECK CMD port=$(pihole-FTL --config dns.port); \
    if [ "$port" = 0 ]; then pgrep -x pihole-FTL >/dev/null; \
    else dig -p "$port" +short +norecurse +retry=0 @127.0.0.1 pi.hole; fi || exit 1

ENTRYPOINT ["tini","--","start.sh"]
