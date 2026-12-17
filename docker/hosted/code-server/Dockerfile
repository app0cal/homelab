FROM lscr.io/linuxserver/code-server:latest

RUN apt-get update && apt-get install -y \
    build-essential \
    clang \
    python3 \
    python3-pip \
    git \
    cmake \
    tree \
    ripgrep\
    man-db\
    manpages\
    && yes | unminimize \ 
    && rm -rf /var/lib/apt/lists/*

