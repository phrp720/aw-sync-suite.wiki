The following table provides details on configurable settings:

| Flag                | Environment Variable | Config Key         | Description                                                                                                                                                                | Required | Default                  |
|---------------------|----------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------------|
| `-service`          | -                    | -                  | Runs the agent as a service.                                                                                                                                               | ❌        | -                        |
| `-immediate`        | -                    | -                  | Runs the synchronizer once immediately.                                                                                                                                    | ❌        | -                        |
| `-awUrl`            | `ACTIVITY_WATCH_URL` | `awUrl`            | URL of the ActivityWatch server.                                                                                                                                           | ✅        | http://localhost:5600    |
| `-prometheusUrl`    | `PROMETHEUS_URL`     | `prometheusUrl`    | URL of the Prometheus server.                                                                                                                                              | ✅        | -                        |
| `-prometheusAuth`   | `PROMETHEUS_AUTH`    | `prometheusAuth`   | Bearer Auth for prometheus(if prometheus is [protected via nginx](https://github.com/phrp720/aw-sync-suite/tree/master/aw-sync-center#prometheus-with-nginx-secure-setup)) | ❌        | -                        |
| `-cron`             | `CRON`               | `cron`             | Cron expression to schedule syncs.                                                                                                                                         | ❌        | Every 5 minutes          |
| `-excludedWatchers` | `EXCLUDED_WATCHERS`  | `excludedWatchers` | List of watchers to exclude(Pipe-separated for env or flag).                                                                                                               | ❌        | -                        |
| `-userId`           | `USER_ID`            | `userId`           | Identifier for user nickname; defaults to hostname if not specified.                                                                                                       | ❌        | hostname or Generated ID |
| `-includeHostname`  | `INCLUDE_HOSTNAME`   | `includeHostname`  | if true,agent adds the hostname to its metrics                                                                                                                             | ❌        | false                    |

### Configuration Hierarchy

Settings are prioritized in the following order:
1. **Configuration File** (`aw-sync-agent.yaml`): Base configuration settings and filtering.
2. **Environment Variables**: Override settings from the configuration file.
3. **Command-Line Flags**: Highest priority, override both file and environment settings.

