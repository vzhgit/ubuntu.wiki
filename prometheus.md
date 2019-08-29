To check config:
`promtool check config  /etc/prometheus/prometheus.yaml`

Reload config:
`killall -HUP prometheus` or run with `--web.enable-lifecycle` command line flag to have possibility do it through sending next command: `curl -X POST http://localhost:9090/-/reload`