# The trixie-based PostGIS image has PGDG packages for PostgreSQL 15 through 19.
FROM --platform=linux/amd64 postgis/postgis:19-3.7

LABEL maintainer="PgDD Project - https://github.com/rustprooflabs/pgdd"

ARG USER=docker
ARG UID=1000
ARG GID=1000
ARG PGRXVERSION

RUN useradd -m ${USER} --uid=${UID}


ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y make wget curl gnupg git postgresql-common

RUN apt-get update && apt-get upgrade -y --fix-missing
RUN apt-get install -y --fix-missing \
        clang llvm libclang-dev libz-dev strace pkg-config \
        libicu-dev \
        libxml2 libxml2-dev libreadline8 libreadline-dev \
        flex bison libbison-dev build-essential \
        zlib1g-dev libxslt-dev libssl-dev libxml2-utils xsltproc libgss-dev \
        libldap-dev libkrb5-dev gettext tcl-tclreadline tcl-dev libperl-dev \
        libpython3-dev libprotobuf-c-dev libprotobuf-dev gcc \
        ruby ruby-dev rubygems \
        postgresql-15 postgresql-server-dev-15 \
        postgresql-16 postgresql-server-dev-16 \
        postgresql-17 postgresql-server-dev-17 \
        postgresql-18 postgresql-server-dev-18 \
        postgresql-19 postgresql-server-dev-19 \
    && apt autoremove -y


RUN gem install --no-document fpm


USER ${UID}:${GID}
WORKDIR /home/${USER}

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs > rustup.sh
ENV PATH="/home/${USER}/.cargo/bin:${PATH}"

RUN /bin/bash rustup.sh -y \
    && cargo install --locked cargo-pgrx --version ${PGRXVERSION}
