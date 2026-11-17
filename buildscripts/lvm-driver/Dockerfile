# The driver's only crypto is Go's FIPS module, so the image ships no OpenSSL at all.
FROM alpine:3.23.5@sha256:fd791d74b68913cbb027c6546007b3f0d3bc45125f797758156952bc2d6daf40 AS build
# OpenSSL is only pulled in via python3 (xfs_scrub_all/xfs_protofile) and busybox's ssl_client, none used by the driver.
RUN apk add -q --no-cache --root /rootfs --initdb --keys-dir /etc/apk/keys --repositories-file /etc/apk/repositories \
      busybox lvm2 util-linux device-mapper btrfs-progs-extra xfsprogs xfsprogs-extra e2fsprogs e2fsprogs-extra ca-certificates-bundle \
 && apk info -q --root /rootfs -L ssl_client python3 pyc python3-pyc python3-pycache-pyc0 libssl3 libcrypto3 2>/dev/null \
      | grep -E '^[a-z]' | sed 's|^|/rootfs/|' | xargs rm -rf \
 && rm -rf /rootfs/usr/lib/python3* /rootfs/usr/include/python3* /rootfs/usr/lib/engines-3 /rootfs/usr/lib/ossl-modules \
      /rootfs/etc/apk /rootfs/lib/apk /rootfs/var/cache/apk
RUN apk add -q --no-cache scanelf \
 && ! { find /rootfs -name 'libcrypto.so*' -o -name 'libssl.so*'; scanelf -qRn /rootfs | grep -E 'libcrypto|libssl'; } | grep .

FROM scratch
COPY --from=build /rootfs /

ARG DBUILD_DATE
ARG DBUILD_REPO_URL
ARG DBUILD_SITE_URL

COPY lvm-driver /usr/local/bin/

LABEL org.label-schema.name="lvm-driver"
LABEL org.label-schema.description="OpenEBS LVM LocalPV Driver"
LABEL org.label-schema.schema-version="1.0"
LABEL org.label-schema.build-date=$DBUILD_DATE
LABEL org.label-schema.vcs-url=$DBUILD_REPO_URL
LABEL org.label-schema.url=$DBUILD_SITE_URL

ENTRYPOINT ["/usr/local/bin/lvm-driver"]
EXPOSE 7676
