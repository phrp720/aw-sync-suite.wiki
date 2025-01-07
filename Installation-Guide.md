
## Download the Latest Release

1. Visit the [Releases Page](https://github.com/phrp720/aw-sync-suite/releases/).
2. Pick the .zip file for your platform:
   - 🖥️ **Windows/Linux Agent**: Lightweight agents to sync data.
   - ☁️ **Aw-Sync-Center**: The central Prometheus-Grafana setup.
   - 📦 **Aw-Sync-Suite**: Includes everything in one bundle.
3. Extract the contents of the selected `.zip` file(s) into your desired directory.

## Deploy **aw-sync-center**
If you downloaded **Aw-Sync-Suite** or **Aw-Sync-Center**:

1. Navigate to the `aw-sync-center` directory:
   ```bash
   cd aw-sync-center
   ```
2. Start the cloud components (Prometheus and Grafana) using Docker Compose:
   ```bash
   docker-compose -f docker-compose-default.yaml up
   ```

This command launches all necessary services for centralized data collection and visualization.

> [!Note]
> To secure Prometheus endpoints with Bearer token authentication, follow the instructions [here](https://github.com/phrp720/aw-sync-suite/tree/master/aw-sync-center#prometheus-with-nginx-secure-setup).


## Configure and Run **aw-sync-agent**

If you downloaded **Aw-Sync-Suite** or **Windows/Linux Agent**, follow these steps:

1. Navigate to the place where  agent is located:
    - **Aw-Sync-Suite**: `aw-sync-suite/aw-sync-agent/windows` or `aw-sync-suite/aw-sync-agent/linux`
    - **Windows Agent**: `aw-sync-agent-{version}-windows-86_64/windows`
    - **Linux Agent**: `aw-sync-agent-{version}-linux-86_64/linux`
2. Open and configure the `aw-sync-agent.yaml` file:
    - Specify the Prometheus and ActivityWatch endpoints.
    - Adjust other [settings](https://github.com/phrp720/aw-sync-suite/wiki/Agent-Configuration) and [filters](https://github.com/phrp720/aw-sync-suite/wiki/Data-Filtering) if needed.

> [!Tip]
> Before starting the agent you can run the agent with the flag `-testConfig` to see your agent configurations, filters, and categories.

### Run the Agent
You can run **aw-sync-agent** in one of the following ways:

1. **As an Executable**
    - Run the executable directly. The terminal needs to remain open:
        - Windows:
          ```cmd
          .\aw-sync-agent.exe
          ```
        - Linux/macOS:
          ```bash
          ./aw-sync-agent
          ```

2. **As a System Service**
    - Run the agent as a background service.
    - **Important**:
        - On **Windows**, you must open the terminal as an administrator to create the service successfully:
          ```cmd
          .\aw-sync-agent.exe -service
          ```
        - On **Linux**, use the following command:
          ```bash
          ./aw-sync-agent -service
          ```

3. **As a Docker Container**
    - Use Docker to run the agent in a container:
      ```bash
      docker run -v /path/to/aw-sync-agent.yaml:/opt/aw-sync-agent.yaml phrp5/aw-sync-agent:latest
      ```
> [!Important]  
> Replace `/path/to/aw-sync-agent.yaml` with the actual path to your configuration file.

> [!Tip]
> - Find the latest Docker images [here](https://hub.docker.com/r/phrp5/aw-sync-agent/tags).
> - Example Docker Compose setups are available [here](https://github.com/phrp720/aw-sync-suite/tree/master/aw-sync-agent/examples).
> - For detailed configuration options, check [this guide](https://github.com/phrp720/aw-sync-suite/wiki/Agent-Configuration).


## Visualize in Grafana

1. Open Grafana in your browser.
2. Add Prometheus as a data source.
3. Import the pre-built dashboard (available [here](https://github.com/phrp720/aw-sync-suite/tree/master/aw-sync-center/grafana/dashboards)) to visualize ActivityWatch data.

> [!Warning]
> Querying an entire year or more in Grafana is a very heavy operation and will likely take some time to load.
