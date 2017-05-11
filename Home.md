Welcome to the dockers wiki!

pip install --upgrade setuptools


yum install centos-release-scl.noarch python34.x86_64 

yum install scl-utils-build

scl enable python34

http://ask.xmodulo.com/install-python3-centos.html


**************************************
FROM alpine:3.5

RUN apk add --no-cache python3 && \
    apk add --no-cache nodejs && \
    python3 -m ensurepip && \
    rm -r /usr/lib/python*/ensurepip && \
    pip3 install --upgrade pip setuptools && \
    rm -r /root/.cache

#FROM python:3
ENV PYTHONUNBUFFERED 1
RUN mkdir /code

#ADD requirements.txt /code/
COPY wikilegis /code/
WORKDIR /code
RUN npm install -g
RUN npm install -g bower

RUN addgroup -S wikilegis && adduser -S -g wikilegis wikilegis
RUN apk add --no-cache git gcc
RUN apk add --no-cache python3-dev
RUN apk add --no-cache musl-dev
RUN apk add --no-cache jpeg-dev zlib-dev

RUN pip install gdal
RUN pip install -r requirements.txt

RUN chown -R wikilegis.wikilegis /code
USER wikilegis

RUN bower install normalize-css


#ADD . /code/

~
"Dockerfile" 36L, 763C                             