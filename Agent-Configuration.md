<p>The <code inline="">aw-sync-agent</code> offers flexibility in configuration through three layers: <strong>configuration file</strong>, <strong>environment variables</strong>, and <strong>command-line flags</strong>.

However, note that <strong>filters can only be defined in the configuration file</strong> and cannot be set via environment variables or command-line flags. 

The table below details all configurable settings, their purpose, and their defaults.</p>
<h3><strong>Configuration Hierarchy</strong></h3>
<p>Settings are applied in the following order of priority:</p>
<ol>
<li><strong>Command-Line Flags</strong>: Highest priority, overrides all other settings.</li>
<li><strong>Environment Variables</strong>: Override settings in the configuration file.</li>
<li><strong>Configuration File</strong> (<code inline="">aw-sync-settings.yaml</code>): Base settings located in the  <code inline="">config</code> folder.</li>
</ol>
<h3><strong>Configurable Settings</strong></h3>


| Flag                | Environment Variable | Config Key         | Description                                                                                                                                                                           | Required | Default                  |
|---------------------|----------------------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------------|
| -service            | -                    | -                  | Runs the agent as a continuous service.                                                                                                                                               | ❌        | -                        |
| -immediate          | -                    | -                  | Executes the synchronization process once immediately.                                                                                                                                | ❌        | -                        |
| -testConfig         | -                    | -                  | Prints the agent settings,filter(not raw) and categories results                                                                                                                      | ❌        | -                        |
| -awUrl              | ACTIVITY_WATCH_URL   | awUrl              | URL of the ActivityWatch server to fetch data from.                                                                                                                                   | ✅        | http://localhost:5600    |
| -prometheusUrl      | PROMETHEUS_URL       | prometheusUrl      | URL of the Prometheus server for sending metrics.                                                                                                                                     | ✅        | -                        |
| -prometheusAuth     | PROMETHEUS_AUTH      | prometheusAuth     | Bearer token for Prometheus authentication (useful when secured via NGINX).                                                                                                           | ❌        | -                        |
| -cron               | CRON                 | cron               | Cron expression to schedule periodic syncs .It conforms to the standard as described by the [Cron wikipedia page](https://en.wikipedia.org/wiki/Cron).                                | ❌        | Every 5 minutes          |
| -excludedWatchers   | EXCLUDED_WATCHERS    | excludedWatchers   | List of ActivityWatch watchers to exclude from syncing (use pipe `\|` for multiple entries in flags or environment variables).                                                        | ❌        | -                        |
| -plugins            | PLUGINS              | plugins            | List of [plugins](https://github.com/phrp720/aw-sync-suite-plugins) that are going to be enabled to the agent (use pipe `\|` for multiple entries in flags or environment variables). | ❌        | -                        |
| -pluginsStrictOrder | PLUGINS_STRICT_ORDER | pluginsStrictOrder | When set to true,executes the plugins with the given order                                                                                                                            | ❌        | false                    |
| -userId             | USER_ID              | userId             | Custom identifier for the user; defaults to the system hostname or a generated ID if unspecified.                                                                                     | ❌        | Hostname or Generated ID |
| -includeHostname    | INCLUDE_HOSTNAME     | includeHostname    | When set to true, appends the hostname to the exported metrics for better identification in multi-user environments.Otherwise the host value is set to `Unknown`                      | ❌        | false                    |
| -checkpoint    | CHECKPOINT     | checkpoint    | The full path to save the checkpoint checkpoint.If not used the default file is the `checkpoint.json` and is saved on the same directory                    | ❌        | `checkpoint.json`                    |
### Configuration Examples
<ol>
<li>
<p><strong>Using Command-Line Flags</strong>:</p>
<pre><code class="language-bash">./aw-sync-agent -awUrl=http://localhost:5600 -prometheusUrl=http://prometheus.local -cron="*/5 * * * *"
</code></pre>
</li>
<li>
<p><strong>Using Environment Variables</strong>:</p>
<pre><code class="language-bash">export ACTIVITY_WATCH_URL=http://localhost:5600
export PROMETHEUS_URL=http://prometheus.local
export CRON="*/5 * * * *"
./aw-sync-agent
</code></pre>
</li>
<li>
<p><strong>Using the Configuration File (<code inline="">aw-sync-agent.yaml</code>)</strong>:</p>
<pre><code class="language-yaml">awUrl: "http://localhost:5600"
prometheusUrl: "http://prometheus.local"
cron: "*/5 * * * *"
excludedWatchers:
  - "aw-watcher-afk"
  - "aw-watcher-window"
plugins:
  - "filters"
pluginsStrictOrder: false
userId: "custom-user-id"
includeHostname: true
</code></pre>
</li>
</ol>
