Welcome to the log4rs wiki!

```yml
refresh_rate: 5 seconds
appenders:
  file:
    kind: rolling_file
    path: "logs/web-service.log"
    encoder:
      pattern: "{d(%Y-%m-%d %H:%M:%S%.3f)} {l} {t} - {m}{n}"
    policy:
      kind: compound
      trigger: 
        kind: daily
      roller:
        kind: daily_file
        base: 1
        count: 5
        pattern: "logs/web-service.log.{}"
root:
  level: warn
  appenders:
    - file
loggers:
  actix_web:
    level: warn
  webcommon:
    level: info
    appenders:
      - file
    additive: false
```