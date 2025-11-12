FROM rust:slim-trixie
RUN apt-get update 
RUN apt-get install -y build-essential pkg-config git
RUN apt-get install -y libffi-dev libsqlite3-dev zlib1g-dev libbz2-dev libreadline-dev libncurses5-dev libncursesw5-dev libxml2-dev libxmlsec1-dev liblzma-dev
WORKDIR /app
