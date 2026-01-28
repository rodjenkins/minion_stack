FROM debian:bookworm

WORKDIR /workspace

# Update package lists
RUN apt-get update && \
  apt-get install -y --no-install-recommends sudo git && \
  rm -rf /var/lib/apt/lists/*

# Create rodj user and group
RUN groupadd rodj && \
    useradd -g rodj -m -s /bin/bash rodj