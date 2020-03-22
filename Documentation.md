[Puffer](https://puffer.stanford.edu) is an open-source "YouTube TV" built from scratch, streaming live television channels for free over the Internet. It is operated as an open research platform for the community to design and validate video streaming, congestion control, and network prediction algorithms. Please refer to our [research paper](https://puffer.stanford.edu/static/puffer/documents/puffer-paper.pdf) for more details.

As a production-grade system with a large codebase and more than 100,000 users today, building Puffer locally is certainly a non-trivial task. You may want to focus only on the components that are of interest to you, and feel free to let us know in the [Google group](https://groups.google.com/forum/#!forum/puffer-stanford) if anything is not clear or what we can do to simplify the process.

## Prerequisite compilation

### Clone and fetch submodules
```
git clone https://github.com/StanfordSNR/puffer  
cd puffer/
./fetch-submodules.py
```
Unless otherwise specified, all the relative paths in this documentation refer to locations relative to `puffer/`.

### Install dependencies
```
automake
cmake (to compile third_party/libwebm)
gcc >= 7.0
g++ >= 7.0
python3
wget
libmpeg2-4-dev
opus-tools
libopus-dev
libsndfile-dev
libavformat-dev
libavutil-dev
libpq-dev
libyaml-cpp-dev
libssl-dev
libcrypto++-dev
liba52-dev
ffmpeg
libpqxx >= 6.2.5 (by building https://github.com/jtv/libpqxx.git)
```

### Generate an SSL certificate
Puffer's media server, which uses secure WebSocket to transmit video to clients, requires an SSL certificate to establish the connection. You may generate an SSL certificate using any method in your favor; a self-signed certificate suffices for testing purpose.

### Compile
```
./autogen.sh
./configure
make -j
```

## Web server (`src/portal`)

## Media server (`src/media-server`)

## Add your own ABR algorithm (`src/abr`)

## Monitoring system (`src/monitoring`)

## Encoding pipeline
