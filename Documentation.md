[Puffer](https://puffer.stanford.edu) is an open-source "YouTube TV" built from scratch, streaming live television channels for free over the Internet. It is operated as an open research platform for the community to design and validate adaptive bitrate (ABR) algorithms, congestion control, and network prediction algorithms. Please refer to our [research paper](https://puffer.stanford.edu/static/puffer/documents/puffer-paper.pdf) for more details.

As a production-grade system with a large codebase and more than 100,000 users today, building Puffer locally is certainly a non-trivial task. You may want to focus only on the components that are of interest to you, and feel free to let us know in the [Google group](https://groups.google.com/forum/#!forum/puffer-stanford) if anything is not clear or what we can do to simplify the process.

This documentation has only been tested on Ubuntu 18.04, so we recommend building on Ubuntu >=18.04.

## Prerequisite compilation

1. Clone and fetch submodules:
    ```
    git clone https://github.com/StanfordSNR/puffer  
    cd puffer/
    ./fetch-submodules.py
    ```
    
    Unless otherwise specified, all the relative paths in this documentation refer to locations relative to `puffer/`.

2. Install dependencies:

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

3. Puffer's media server normally uses a secure WebSocket to transmit video to clients, which would require an SSL certificate to establish the connection. For simplicity, let's compile a non-secure WebSocket server without the need of an SSL certificate.

    ```
    ./autogen.sh
    ./configure
    make -j CXXFLAGS='-DNONSECURE'
    ```

## Web server and media server
Puffer's web server hosts the [website](https://puffer.stanford.edu) (including a JavaScript video client) and authenticates users. When an authenticated user starts playing a TV channel, the video client will establish a WebSocket connection with one of Puffer's media server, which runs one of a set of ABR or congestion control algorithms. Playing video locally through Puffer would require setting up both the web server and the media server.

1. Install pip3 (`python3-pip`) and use pip3 to install Python modules:

    ```
    pip3 install django django[argon2] psycopg2-binary
    ```

    Make sure Django's version is >= 2.1, and randomly generate a string to be used as the web 
    server key.

2. Install PostgreSQL, which stores user information and experimental configuration (e.g., which ABR algorithms and their parameters are being tested). As an example throughout the documentation, you need to configure it to run on `127.0.0.1:5432`, create a database called `puffer`, and create a user `puffer` with all privileges. Make sure you are able to connect to the local Postgres database using the connection string:

    ```
    host=127.0.0.1 port=5432 dbname=puffer user=puffer password=<postgres password>
    ```

3. Create environment variables to securely store your web server key and Postgres password. For instance, you may append two lines to `~/.bashrc`

    ```
    export PUFFER_PORTAL_SECRET_KEY='<web server key>'
    export PUFFER_PORTAL_DB_KEY='<postgres password>'
    ```

    and `source ~/.bashrc`.

4. Create a YAML file `settings.yml` under `src/`; it controls almost every configuration of Puffer. For now, just put in

    ```
    portal_settings:
      allowed_hosts:
        - 127.0.0.1
      debug: false
      secret_key: PUFFER_PORTAL_SECRET_KEY
    postgres_connection:
      host: 127.0.0.1
      port: 5432
      dbname: puffer
      user: puffer
      password: PUFFER_PORTAL_DB_KEY
    ws_base_port: 50000
    experiments:
    - num_servers: 1
      fingerprint:
        abr: linear_bba
        abr_config:
          upper_reservoir: 0.9
        cc: bbr
    enable_logging: false
    ```

    The current settings let us run a single server at port 50000, using the simplest ABR algorithm [BBA](http://yuba.stanford.edu/~nickm/papers/sigcomm2014-video.pdf) without logging any data.

5. Apply Puffer's database schema to Postgres database

    ```
    ./src/portal/manage.py migrate
    ```

6. Serve static files (e.g., JavaScript and CSS) by creating a symbolic link to `third_party/dist-for-puffer`

    ```
    ln -s third_party/dist-for-puffer src/portal/puffer/static/puffer/dist
    ```

7. Start a development web server with

    ```
    ./src/portal/manage.py runserver 127.0.0.1:8080
    ```

    Visit `127.0.0.1:8080` to verify that the home page of Puffer displays correctly, and you could sign up and sign in.

8. Download pre-recorded [TV clips](https://storage.googleapis.com/puffer-stanford-public/media-181230.tar.gz) for testing purpose. After uncompressing the tar file into, say,  `/home/media-181230`, you need to append the lines below to `src/settings.yml`:

    ```
    media_dir: /home/media-181230
    enforce_moving_live_edge: false
    channels:
      - abc
      - nbc
      - fox
      - pbs
      - cbs
      - univision
    channel_configs:
      abc:
        live: true
        video:
          1280x720: [20, 22, 24, 26]
          854x480: [22, 24, 26]
          640x360: [24, 26]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
      nbc:
        live: true
        video:
          1920x1080: [22, 24]
          1280x720: [20, 22, 24, 26]
          854x480: [24, 26]
          640x360: [24]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
      fox:
        live: true
        video:
          1280x720: [20, 22, 24, 26]
          854x480: [22, 24, 26]
          640x360: [24, 26]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
      pbs:
        live: true
        video:
          1920x1080: [22, 24]
          1280x720: [20, 22, 24, 26]
          854x480: [24, 26]
          640x360: [24]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
      cbs:
        live: true
        video:
          1920x1080: [22, 24]
          1280x720: [20, 22, 24, 26]
          854x480: [24, 26]
          640x360: [24]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
      univision:
        live: true
        video:
          1280x720: [20, 22, 24, 26]
          854x480: [22, 24, 26]
          640x360: [24, 26]
          426x240: [26]
        audio:
          - 128k
          - 64k
          - 32k
        present_delay_chunk: 300
    ```

    where `enforce_moving_live_edge` allows for testing pre-recorded video (instead of live streaming), and the bitrate ladder of each channel must match what has been pre-encoded in the media archive.

9. Finally, run Puffer's media server with

    ```
    ./src/media-server/run_servers src/settings.yml
    ```

    and click on "Watch TV" to play the pre-recorded TV clips.

## Add your own ABR algorithm (TODO)

Check out the existing ABR algorithms in `src/abr`.

## Logging data and monitoring system (TODO)

## Encoding pipeline (TODO)
