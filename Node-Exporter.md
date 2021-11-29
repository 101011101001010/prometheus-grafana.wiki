Node Exporter exports most of the host metrics that can be found on Nagios to Prometheus.

= Setup =
The exporter is installed on the <u>'''client'''</u> machine.

== Download ==
The exporter can be downloaded directly via GitHub: https://github.com/prometheus/node_exporter/releases

Command reference:

'''Replace [version_number] with desired Node Exporter version'''
<source>
sudo wget https://github.com/prometheus/node_exporter/releases/download/v[version_number]/node_exporter-[version_number].linux-amd64.tar.gz
tar xvfz node_exporter-[version_number].linux-amd64.tar.gz
</source>

== Configuration ==

Node exporter works right out of the box without additional configuration. However, for our use case, Node Exporter needs to be started with the processes parameter, to collect metrics pertaining to processes on the machine.
<source>
node_exporter --collector.processes
</source>

=== Prometheus ===
Prometheus needs to be configured to scrape from the Node Exporter. An exmaple configuration is as follows:

<source lang='yml'>
  - job_name: 'some_job_name'
    scrape_interval: 5s
    static_configs:
      - targets: ['myhost.com:9100']
</source>

Note that the target should be the client host, not the server (Prometheus) host. By default, the exporter runs on port <code>9100</code>.

== Starting as a service ==
The service configuration file can be found in this repository under <code>prometheus/node_exporter/node-exporter.service</code>. A separate <code>node_exporter</code> user is used to start the service, which can be added using the following command:
<source>sudo useradd -rs /bin/false node_exporter</source>

The service can be enabled and started using the following commands
<source>
sudo systemctl enable node-exporter
sudo systemctl start node-exporter
</source>

= Additional Metrics =

There are several metrics that Node Exporter does not collect out of the box, namely:
# APT package status
# No. of users connected via SSH
# SSH status
# HTTP/HTTPS latency

Textfile collectors can be used to collect metrics #1 and #2 on the client machine. A SSH exporter and Blackbox exporter can be used to collect metrics #3 and #4, respectively.

== Textfile Collector ==

Textfile collectors can be treated as extensions to Node Exporter. 

Metrics can be manually written to and stored in <code>.prom</code> files. These files are recognised by Node Exporter and the metrics within are appended to the export output.

Generally, a bash script is used to run certain commands and output Prometheus-readable metrics to a <code>.prom</code> file. Node Exporter will then need to be started with an additional text collector parameter. An example to obtain the no. of users connected via SSH is used to illustrate the setup:

'''Bash script -- <code>users.sh</code>'''
<source lang="bash">
USERS=$(who | wc -l)

echo "# HELP node_current_users Current user count."
echo "# TYPE node_current_users gauge"
echo "node_current_users ${USERS}"
</source>

# No. of users obtained via the command: <code>who | wc -l</code>
# Prometheus-readable metrics output using <code>echo</code>.

'''Using a cron job to periodically run the script and output to a <code>.prom</code> file.

<source>
*/5 * * * *     root    /usr/share/node_exporter/users.sh >| /var/lib/node_exporter/users.prom || true
</source>

'''Starting Node Exporter with an additional textfile collector parameter'''
<source>
node_exporter --collector.processes --collector.textfile.directory=/var/lib/node_exporter 
</source>

Note that the directory should match the directory of the <code>.prom</code> files (see directory of <code>users.prom</code> in the cronjob block).

Subsequently, additional <code>.prom</code> files may be added to the same directory for Node Exporter to pick up. 

=== Current Configuration ===
The current textfile collector setup / configuration can be found in this repository under <code>prometheus/node_exporter/textfile_collectors</code>.

== SSH Exporter ==
'''''See [https://github.com/101011101001010/Prometheus-Grafana/wiki/SSH-Exporter SSH Exporter]'''''

== Blackbox Exporter ==
'''''See [https://github.com/101011101001010/Prometheus-Grafana/wiki/Blackbox-Exporter Blackbox Exporter]'''''

