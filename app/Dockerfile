FROM ubuntu:25.10 AS build-stage

EXPOSE 80

# Update registry and upgrade system packages
RUN apt update
RUN apt upgrade -y

# Install tools, remove apt lists
RUN apt install build-essential clang cmake curl git libpq-dev libssl-dev make -y 

# Download dependencies
WORKDIR /collaboration/deps

# CivetWeb
# WORKDIR /collaboration/deps/civetweb
RUN git clone https://github.com/f3d0rov/civetweb.git --depth 1 && \
	cd civetweb && \
    make lib && \
    make install-lib && \
	cd .. && \
	rm civetweb -rf

# pqxx
RUN git clone https://github.com/jtv/libpqxx.git --depth 1 -b 7.9.0 && \
	cd libpqxx && \
    ./configure --disable-shared && \
    make && \
    make install && \
	cd .. && \
	rm libpqxx -rf

# Jed# C++ SMTP Client Library
RUN git clone https://github.com/jeremydumais/CPP-SMTPClient-library.git --depth 1 --branch v1.1.11 && \
    cd CPP-SMTPClient-library && \
	mkdir build && \
	cd build && \
	cmake -DBUILD_SHARED_LIBS=OFF .. && \
	cmake --build . --config Release && \
	make install && \
	cp /usr/local/lib/smtpclient/libsmtpclient.a /usr/local/lib && \
	cd /collaboration/deps/ && \
	rm CPP-SMTPClient-library -rf

# Download the main project
WORKDIR /collaboration
RUN git clone https://github.com/f3d0rov/collaboration.git --depth 1 --branch smtp-upgrade && \
  	cd collaboration/backend && \
 	make && \
	rm obj -rf

FROM ubuntu:25.10

RUN useradd -m collab && \
	chown collab .
USER collab

COPY --from=build-stage /usr/local/lib/ /usr/local/lib/
COPY --from=build-stage /usr/lib/x86_64-linux-gnu /usr/lib/x86_64-linux-gnu
COPY --from=build-stage /collaboration/collaboration/ /collaboration/collaboration/
ENTRYPOINT ["/collaboration/collaboration/backend/build/collab-server", "--port", "80", "--db-config", "/collaboration/config/db-config.json", "--db-connections", "4", "--no-smtp", "--domain", "${VIRTUAL_HOST}" ]
