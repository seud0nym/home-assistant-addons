# https://developers.home-assistant.io/docs/apps/configuration#app-dockerfile
# Supported images can be found at https://github.com/home-assistant/docker-base/pkgs/container/base-python#python-images
FROM ghcr.io/home-assistant/base-python:3.15-alpine3.24

# Update all available packages to mitigate vulnerabilities
RUN apk upgrade --update --no-cache --available

# Mitigate Snyk findings for Alpine 3.24 and Python 3.14
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDCRYPTOTLS-18858453
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDCRYPTOX509-21400137
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDENCODINGASN1-18858463
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDENCODINGXML-18858455
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDHTMLTEMPLATE-18858461
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDNET-18858450
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDNETHTTP-18858429
#  -  https://security.snyk.io/vuln/SNYK-GOLANG-STDNETURL-18858438
RUN rm -f /usr/bin/tempio

# Mitigate Snyk findings for Alpine 3.24 and Python 3.15
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-23200925
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-24446377
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-24446379
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-24543482
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-24543483
# - https://security.snyk.io/vuln/SNYK-ALPINE324-BUSYBOX-24543484
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390820
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390821
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390822
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390823
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390824
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390825
# - https://security.snyk.io/vuln/SNYK-ALPINE324-KRB5-24390826
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22636290
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994807
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994809
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994811
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994812
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994816
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994817
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994818
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994820
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994821
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994822
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994823
# - https://security.snyk.io/vuln/SNYK-ALPINE324-LIBXML2-22994824
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-22602641
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-22602642
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-22602643
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-22602645
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-22602647
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23202100
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23202101
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23221325
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23221326
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23221327
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23221328
# - https://security.snyk.io/vuln/SNYK-ALPINE324-OPENSSL-23221329
RUN apk update && \
    apk add --no-cache 'openssl>=3.5.9-r2' 'libcrypto3>=3.5.9-r1' 'libssl3>=3.5.9-r1' 'busybox>=1.37.0-r35' 'krb5-libs>=1.22.4-r0' 'libxml2>=2.13.9-r5'

# Mitigate Snyk findings for Alpine 3.24 and Python 3.15 (sqlite fixed in 3.54.1-r0, not yet available)
# sigenergy2mqtt does not use sqlite3, so remove sqlite-libs from the Python runtime dependencies
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028489
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028490
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028493
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028494
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028495
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028498
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028499
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028501
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028511
# - https://security.snyk.io/vuln/SNYK-ALPINE324-SQLITE-24028561
RUN deps="$(apk info -R .python-rundeps | grep -v -e 'depends on:' -e sqlite -e '^$')" && \
    apk add --no-cache --virtual .python-rundeps-nosqlite $deps && \
    apk del --no-cache .python-rundeps sqlite-libs

ENV PYTHONUNBUFFERED=1

COPY rootfs /
RUN chmod +x /etc/services.d/sigenergy2mqtt/*

RUN pip install --root-user-action=ignore --break-system-packages --no-cache-dir /dist/sigenergy2mqtt-2026.12.19a5-py3-none-any.whl
