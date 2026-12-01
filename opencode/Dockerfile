FROM ghcr.io/anomalyco/opencode:latest

USER root

# Maak de opencode gebruiker en home-directory expliciet aan
RUN addgroup -g 1000 opencode \
 && adduser -u 1000 -G opencode -s /bin/sh -D opencode

RUN apk add --no-cache \
    git \
    python3 \
    py3-yaml \
    py3-jinja2 \
    py3-pip \
    nodejs \
    npm \
 && rm -rf /var/cache/apk/* /tmp/* /root/.cache /root/.npm


RUN mkdir -p /home/opencode/.cache /workspace \
 && chown -R opencode:opencode /home/opencode /workspace

USER opencode
ENV HOME=/home/opencode
WORKDIR /workspace
