The SSH exporter checks if an endpoint can be accessed via SSH. 

= Setup =
The exporter is installed on the <u>'''server'''</u> machine.

== Download ==
The exporter can be downloaded via GitHub or Go.

'''GitHub:''' https://github.com/treydock/ssh_exporter/releases
<source>
sudo wget https://github.com/treydock/ssh_exporter/releases/download/v[version_number]/ssh_exporter-[version_number].linux-amd64.tar.gz
tar xvfz ssh_exporter-[version_number].linux-amd64.tar.gz
</source>

'''Go:''' github.com/treydock/ssh_exporter
<source>
go get github.com/treydock/ssh_exporter
</source>

== Configuration ==
Create a configuration file for the exporter.
<source>sudo touch ssh_exporter.yml</source>

Typically, the configuration file looks like this:
<source lang='yml'>
modules:
  [module_name]:
    user: [username]
    private_key: [key_directory]
    timeout: [timeout in seconds]
  [module_name]:
    user: [username]
    private_key: [key_directory]
    timeout: [timeout in seconds]
</source>

Note: the parameters in square brackets are placeholders.

The SSH exporter has a limitation: the private keys used <u>'''must not'''</u> have a passphrase.

=== Prometheus ===
Prometheus needs to be configured to scrape from the Blackbox Exporter. An example configuration is as follows:

<source lang='yml'>
  - job_name: 'ssh'
    metrics_path: /ssh
    scrape_interval: 5s
    static_configs:
      - targets:
        - myhost.com:22
        labels: # Assigning modules defined in SSH exporter
          module: default
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9312
      - source_labels: [module]
        target_label: __param_module
    metric_relabel_configs:
      - regex: "^(module)$"
        action: labeldrop
</source>

By default, the exporter runs on port <code>9312</code> and the metrics path is <code>/ssh</code>. The configuration also uses [https://github.com/101011101001010/Prometheus-Grafana/wiki/Prometheus-Setup#Target_Relabeling target relabeling as described in the Prometheus setup]. 

The <code>modules</code> defined in the SSH exporter configuration needs to be assigned to the <code>static_configs -> targets</code>. From current observations, a module can be assigned to multiple targets, but multiple modules may not be assigned to a target. For example:

'''Valid configuration:'''
<source>
  - targets:
    - myhost.com:22
    - anotherhost.com:22
    labels:
      module: somemodule
</source>

'''Invalid configuration:'''
<source>
  - targets:
    - myhost.com:22
    - anotherhost.com:22
    labels:
      module: 
        - somemodule
        - someothermodule
</source>

=== Current Configuration ===
The current configuration can be found in this repository under <code>prometheus/ssh_exporter/ssh_exporter.yml</code>.

== Starting as a service ==
'''''See also: [https://github.com/101011101001010/Prometheus-Grafana/wiki/Prometheus-Setup#Starting_as_a_service Prometheus - Starting as a service]'''''

The service configuration file can be found in this repository under <code>prometheus/ssh_exporter/ssh-exporter.service</code>.  

