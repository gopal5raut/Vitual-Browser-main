ARG BASE_IMAGE=m1k1o/neko:base
FROM ${BASE_IMAGE}

ARG SRC_URL="https://download.mozilla.org/?product=firefox-latest&os=linux64&lang=en-US"

RUN set -eux; \
    \
    # Install required packages
    apt-get update && \
    apt-get install -y --no-install-recommends \
        wget \
        ca-certificates \
        openbox \
        xz-utils \
        libgtk-3-0 \
        libdbus-glib-1-2 && \
    \
    # Download and install Firefox
    echo "Downloading Firefox from: $SRC_URL" && \
    mkdir -p /usr/lib/firefox && \
    wget --max-redirect=20 -O /tmp/firefox.tar.xz "$SRC_URL" && \
    tar -xJf /tmp/firefox.tar.xz -C /usr/lib/firefox --strip-components=1 && \
    rm -f /tmp/firefox.tar.xz && \
    ln -s /usr/lib/firefox/firefox /usr/bin/firefox && \
    \
    # Set up Firefox profile directory
    mkdir -p /home/neko/.mozilla/firefox/profile.default/extensions && \
    chown -R neko:neko /home/neko/.mozilla/firefox && \
    \
    # Cleanup to reduce image size
    apt-get purge -y xz-utils && \
    apt-get autoremove -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/*
