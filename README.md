groups:
  - name: infra_alerting_rules
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
          team: infra-core
          service: node
          environment: lab
        annotations:
          summary: "Node exporter instance is down"
          description: "L'instance {{ $labels.instance }} est inaccessible depuis plus de 2 minutes."
          runbook: "https://runbooks.lab.example.com/node/InstanceDown"

      - alert: HostHighCPUUsage
        expr: instance:node_cpu_usage:ratio_rate5m > 0.80
        for: 5m
        labels:
          severity: warning
          team: infra-core
          service: node
          environment: lab
        annotations:
          summary: "High CPU usage detected on host"
          description: "L'utilisation CPU de l'instance {{ $labels.instance }} est à {{ $value | humanizePercentage }}."
          runbook: "https://runbooks.lab.example.com/node/HostHighCPUUsage"

      - alert: HostCriticalCPUUsage
        expr: instance:node_cpu_usage:ratio_rate5m > 0.95
        for: 3m
        labels:
          severity: critical
          team: infra-core
          service: node
          environment: lab
        annotations:
          summary: "Critical CPU usage detected on host"
          description: "L'utilisation CPU de l'instance {{ $labels.instance }} a dépassé 95% (actuellement {{ $value | humanizePercentage }})."
          runbook: "https://runbooks.lab.example.com/node/HostCriticalCPUUsage"

      - alert: HostHighMemoryUsage
        expr: instance:node_memory_used:ratio > 0.90
        for: 5m
        labels:
          severity: warning
          team: infra-core
          service: node
          environment: lab
        annotations:
          summary: "High memory usage detected on host"
          description: "L'utilisation mémoire de l'instance {{ $labels.instance }} est de {{ $value | humanizePercentage }}."
          runbook: "https://runbooks.lab.example.com/node/HostHighMemoryUsage"
