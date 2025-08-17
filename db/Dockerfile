FROM postgres:latest

RUN apt update
RUN apt install git -y

WORKDIR /collaboration

RUN git clone https://github.com/f3d0rov/collaboration.git --depth 1 --branch smtp-upgrade
RUN cp /collaboration/collaboration/backend/build/sql/make-db.sql /docker-entrypoint-initdb.d

