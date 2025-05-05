# Monitoring and alerting
Stack:

- ["Prometheus"](https://prometheus.devicehive.com/) for monitoring. User 'admin', for password ask Tatyana or Alexander.
- ["Alert Manager"](https://alertmanager.devicehive.com/) for sending alerts. User 'admin', for password ask Tatyana or Alexander.
- "Node Exporter" for Linux node metrics
- "Blackbox exporter" for testing REST API availability
- Additional "JMX Java agent" exporter added to Kafka container on dev.devicehive.com

# Configuration

Components are installed and configured by Ansible using playbooks from [devicehive-ops](https://github.com/devicehive/devicehive-ops) repository.

