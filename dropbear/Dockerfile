FROM --platform=linux/arm/v7 alpine:3.20

RUN apk add --no-cache \
    build-base \
    wget \
    tar \
    bzip2 \
    linux-headers

RUN wget -q https://matt.ucc.asn.au/dropbear/releases/dropbear-2026.95.tar.bz2 && \
    tar xf dropbear-2026.95.tar.bz2

WORKDIR /dropbear-2026.95
ENV CFLAGS="-DDROPBEAR_SVR_PASSWORD_AUTH=1 -Os"
ENV LDFLAGS="-static"

RUN ./configure \
    --disable-zlib \
    --disable-syslog \
    --disable-lastlog

RUN make -j$(nproc) PROGRAMS="dropbear scp dropbearkey" MULTI=1 STATIC=1 \
    || make PROGRAMS="dropbear scp dropbearkey" MULTI=1 STATIC=1

RUN strip dropbearmulti
