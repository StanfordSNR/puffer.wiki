[Puffer](https://puffer.stanford.edu) is an open-source "YouTube TV" built from scratch, streaming live television channels for free over the Internet. It is operated as an open research platform for the community to design and validate adaptive bitrate (ABR) algorithms, congestion control, and network prediction algorithms. Please refer to our [research paper](https://puffer.stanford.edu/static/puffer/documents/puffer-paper.pdf) for more details.

As a production-grade system with a large codebase and more than 100,000 users today, building Puffer locally is certainly a non-trivial task. You may want to focus only on the components that are of interest to you, and feel free to let us know in the [Google group](https://groups.google.com/forum/#!forum/puffer-stanford) if anything is not clear or what we can do to simplify the process.

This documentation is only tested on Ubuntu 18.04, so we recommend building on Ubuntu >=18.04.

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
Puffer's web server hosts the [website](https://puffer.stanford.edu) (including a Javascript video client) and authenticates users. Playing video locally through Puffer would require setting up both the web server and the media server (see below).

1. Install pip3 (`python3-pip`) and use pip3 to install Python modules:

    ```
    pip3 install django django[argon2] psycopg2-binary
    ```

    Make sure Django's version is >= 2.1, and randomly generate a string to be used as the web 
    server key.

2. Install PostgreSQL, which stores user information and experimental configuration (e.g., which ABR algorithms and their parameters are being tested). Let's configure it to run on `127.0.0.1:5432`, create a database called `puffer`, and a user `puffer` with all privileges. Make sure you are able to connect to the local Postgres database using the connection string

    ```
    host=127.0.0.1 port=5432 dbname=puffer user=puffer password=<postgres password>
    ```

3. Create environment variables to securely store your web server key and Postgres password. For instance, you may add to `~/.bashrc`

    ```
    export PUFFER_PORTAL_SECRET_KEY='<web server key>'
    export PUFFER_PORTAL_DB_KEY='<postgres password>'
    ```

    and `source ~/.bashrc`.

4. Create a YAML file `settings.yml` under `src/`; it controls almost all the configurations of Puffer. For now, put in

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
    ssl_certificate: /absolute/path/to/your/ssl/certificate
    ssl_private_key: /absolute/path/to/your/ssl/private/key
    ws_base_port: 50000
    experiments:
    - num_servers: 1
      fingerprint:
        abr: linear_bba
        abr_config:
          upper_reservoir: 0.9
        cc: bbr
    ```

    Then fill in the correct paths for `ssl_certificate` and `ssl_private_key`. The current settings let us run a single server at port 50000, using the simplest ABR algorithm [BBA](http://yuba.stanford.edu/~nickm/papers/sigcomm2014-video.pdf).

5. Apply Puffer's database schema to Postgres database

    ```
    ./src/portal/manage.py migrate
    ```

6. Configure static resources (e.g., Javascript and CSS) by creating a symlink to `third_party/dist-for-puffer`

    ```
    ln -s third_party/dist-for-puffer src/portal/puffer/static/puffer/dist
    ```

7. Start a development web server

    ```
    ./src/portal/manage.py runserver 127.0.0.1:8080
    ```

    or configure a production web server (e.g., [Nginx](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04)).

## Media server (`src/media-server`)

## Add your own ABR algorithm (`src/abr`)

## Monitoring system (`src/monitoring`)

## Encoding pipeline
