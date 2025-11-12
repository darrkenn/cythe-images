FROM elixir:1.19.2-otp-28-slim
RUN apt-get update && apt-get install -y \
  build-essential pkg-config git \
  libffi-dev libsqlite3-dev zlib1g-dev libbz2-dev \
  libreadline-dev libncurses5-dev libncursesw5-dev \
  libxml2-dev libxmlsec1-dev liblzma-dev \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /app
