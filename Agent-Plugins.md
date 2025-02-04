[Plugins](https://github.com/phrp720/aw-sync-suite-plugins) extend the functionality of the  [Agent](https://github.com/phrp720/aw-sync-suite/tree/master/aw-sync-agent), enhancing its capabilities during the aggregation stage. These plugins are written in Go and are executed dynamically by the agent.


## Comprehensive documentation

- [Available Plugins](https://github.com/phrp720/aw-sync-suite-plugins/wiki/%F0%9F%94%8C-Available-Plugins) – A list of plugins with usage guides.  
- [Plugins Integration Instructions](https://github.com/phrp720/aw-sync-suite-plugins/wiki/%F0%9F%9B%A0%EF%B8%8F--How-to-Integrate-a-Plugin) – How to integrate plugins with the agent.  
- [Plugin Development Guide](https://github.com/phrp720/aw-sync-suite-plugins/wiki/%F0%9F%93%9D-How-to-Create-a-Plugin) – Instructions for creating your own plugins.  

## Workflow

When the `aw-sync-agent` starts, it initializes the chosen plugins specified in the configuration. The workflow is as follows:

1. **Initialization**: 
   - Upon startup, the agent reads the `aw-sync-settings.yaml` file to identify which plugins are enabled.
   - Each plugin is initialized according to its specific requirements, preparing it for data processing.

2. **Data Synchronization**:
   - At every sync cycle, the agent collects data from the local ActivityWatch instance.
   - The collected data is then passed through the initialized plugins sequentially.

3. **Data Processing**:
   - Each plugin processes the data according to its defined functionality (e.g., filtering, transformation).
   - After processing, the plugins return the final dataset that has been modified or filtered as per the plugin logic.

4. **Data Push to Prometheus**:
   - The final processed data is then securely pushed to the Prometheus database using the remote-write feature.
 
### flow-diagram
<div align="center">

![flow-diagram](https://github.com/user-attachments/assets/3dfd4b78-7406-4946-b154-47bddd327370)


</div> 


