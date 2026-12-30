FROM rockylinux:8
LABEL maintainer="Posit Docker <docker@posit.co>"

RUN dnf -y update && \
    dnf -y install \
    # Some R packages rely on the find command in their configuration scripts
    findutils \
    fontconfig \
    glibc-langpack-en \
    perl-Digest-MD5 \
    perl-Getopt-Long \
    sudo \
    vim \
    wget \
    # xz is required to extract TinyTeX .tar.xz binaries
    xz && \
    dnf clean all

# Install TinyTeX
# Newer TeX Live binaries require glibc 2.29.
# Keep the installer and repository on TeX Live 2025 so the package list matches.
# The .tinytex file identifies this installation as TinyTeX.
RUN set -eu; \
    export CTAN_REPO=https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2025/tlnet-final/; \
    install_dir=$(mktemp -d); \
    cd "$install_dir"; \
    wget https://github.com/rstudio/tinytex-releases/releases/download/v2026.03/installer-unix-v2026.03.tar.gz; \
    tar -xzf installer-unix-v2026.03.tar.gz; \
    sh install.sh; \
    mv texlive /opt/TinyTeX; \
    touch /opt/TinyTeX/.tinytex; \
    /opt/TinyTeX/bin/*/tlmgr option sys_bin /usr/local/bin; \
    /opt/TinyTeX/bin/*/tlmgr path add; \
    cd /; \
    rm -rf "$install_dir"

# Install Pandoc
ARG PANDOC_VERSION=2.19.2
RUN ARCH=$([ "$(arch)" = "aarch64" ] && echo "arm64" || echo "amd64") && \
    wget "https://github.com/jgm/pandoc/releases/download/${PANDOC_VERSION}/pandoc-${PANDOC_VERSION}-linux-${ARCH}.tar.gz" -O pandoc.tar.gz && \
    tar -xvf pandoc.tar.gz && \
    mv "pandoc-${PANDOC_VERSION}" /opt/pandoc && \
    ln -s /opt/pandoc/bin/pandoc /usr/local/bin/pandoc && \
    rm pandoc.tar.gz

# Set default locale
ENV LANG=en_US.UTF-8

# Set default timezone
ENV TZ=UTC
