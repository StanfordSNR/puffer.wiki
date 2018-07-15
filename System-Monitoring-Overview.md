# Notes on System Monitoring Setup
## Author: Hudson Ayers

### Control Flow:

Collectd automatically starts up any time the system is started. Collectd
collects system information such as CPU speed/temp, hard disk, network statistics,
and memory statistics. Additional system information can be collected beyond
what is currently displayed in Grafana, the current selection represents the
a what I considered most useful.

Collectd is configured to automatically write system information into
an InfluxDB time series database that is hosted locally on the Puffer machine.
Additional information is written to the influxDB database by other
components of the system. For instance, the scraper.py script now continually
writes SNR information to the database, and the web socket server writes
the number of active streams to a file, from which a cron job runs a shell
script that periodically writes this information into the database.

Finally, Grafana is installed on the puffer machine. Grafana comes with a
server running on port 3000, and includes basic authentication as well as a
user friendly interface for extracting and displaying data. The full monitoring
suite for Puffer can be accessed by clicking on the 'collectd' dashboard.
Several other dashboards are present -- those are dashboards created by others,
which I copied and modified components from to create the collectd dashboard.
(I could not find a way to copy panels without importing the dashboards). Grafana
automatically pulls data from "data sources" such as influxDB. In addition to
the influxDB source, Grafana has also been configured to pull some information
directly from the AmazonRDS Postgres database that contains all of the Django
authentication and user information -- this allows for Grafana to also display
info such as the number of new users, number of unique logins over a given
period of time, and number of distributed (but as of yet unnasigned) access
tokens.

### Startup flow:

To start all of the monitoring processes is relatively simple. Collectd is
configured to run automatically at startup (untested, as I have not
restarted the machine, but I followed the instructions on the website).
Influxdb should be started using:

`sudo systemctl start influxdb`

The grafana server is also configured to start at boot time.

For data sent to influxDB by sources other than collectd, one additional
step must be taken. Information from the web socket server is automatically
written to `/home/puffer/src/puffer/portal/puffer/static/puffer/ws_client_count.log`
whenever the web socket server is running. I realize this is a somewhat unusual
location but for some reason opening a file from the web socket server automatically
writes to this location and I did not play around with absolute file paths for now.
A crontab job runs once every minute and write the info in this file into the
influx database, and this crontab job should persist across system restarts.
To ensure SNR data is correctly written to the database, you must
open a tmux pane and run `ssh -L 8080:10.0.0.3:80 ubuntu@tv-nuc.stanford.edu` and
provide the appropriate password. (Alternative methods for running this forwarder
in the background would also be acceptable). Then, `puffer/src/scraper/scraper.py`
must be run with the argument `127.0.0.1:8080`. This script will continually
write SNR data to the database once every second.

Once all of this has been done, the user can simply navigate to
puffer.stanford.edu:3000, then click the four-suare button in the upper left corner,
then select the dashboard 'collectd'. Sometimes the first access of the page
leads to a 'networking error', refreshing once remedies this. I am not sure
why this happens but doesn't seem like a big deal.

### More in depth configuration and descriptive info:

#### Collectd:

- Installed collectd using apt-get

- Modified `/etc/collectd/collectd.conf`
  - According to www.buffalodatasystems.com/2017/10/24/Getting-started-with-grafana-and-ubuntu-16-04/
  - Additional edits to add more modules (such as the thermal module and cpufreq)

#### Influxdb:

- Install Influxdb per https://docs.influxdata.com/influxdb/v1.6/introduction/installation/

- Started Influxdb using `sudo systemctl start influxdb`

- Added database 'collectd' using influx CLI
- Modified `/etc/influxdb/influxdb.conf`
  - Per same website as in collectd section

- To protect data, enabled influxdb authentication and created two users.
  - admin user has all permissions.
  - 'grafana' user has password 'password' and read only permissions

#### Grafana:

- Removed need for authentication. Non-authenticated users can view the stats.

- In order to modify the page, you must sign in. Username: admin

- If something goes wrong, restart grafana via `sudo systemctl restart grafana-server`

- As of now the
grafana server is not reverse proxied behind the nginx server -- both seem
to run alongside each other without issue. If we want to give the monitoring
server a more reasonable URL, such as puffer.stanford.edu/grafana, we will
have to do so, though I do not think this would be particularly difficult.

- Installed grafana using the most recent stable URL for ubuntu per the Grafana website

- Set up basic Grafana server running on port 3000

- Configured grafana to start at boot time

- `/etc/grafana/grafana.ini` = grafana config file

- Changed password of grafana 'admin' user to our typical password

#### Cron:

- Configured using `crontab -e`

- Currently a single script runs once every minute. This script only handles
writing the number of active streams to the database.

### TODO:

- Move Grafana behind remote proxy Nginx server