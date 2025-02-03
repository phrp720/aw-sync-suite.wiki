The agent is designed to synchronize data from ActivityWatch via its REST API periodically. It processes each bucket sequentially to ensure data integrity and robust error handling. After retrieving the data, the service applies filters, categorizes the results, and pushes the aggregated data to Prometheus using the Write API.

 Below are the key functionalities:

#### **1. Retrieve All Buckets**
- The service calls the `GET /api/0/buckets/` endpoint to retrieve all available buckets from ActivityWatch.
- A configuration file(`aw-sync-agent.yaml`) specifies any watchers whose buckets should be excluded from the process.

#### **2. Fetch of Events**
- For each bucket, the service uses the `GET /api/0/buckets/<bucket_id>/events` to fetch events from ActivityWatch.
  - The request includes a `start` query parameter with the last successfully synced timestamp (if available).

#### **3. Data Aggregation**

- The agent aggregates the data by using the plugin-manager.

#### **4. Push of events in Series**

- After aggregation, the service pushes the custom event data via the Prometheus write data API and **waits until the push operation is confirmed successfully**.

#### **5. Timestamp Management**
- The timestamp of the last successfully pushed event for each bucket is stored in a `checkpoint.json` file.
- This timestamp serves as a starting point for retrieving new events in the next sync, enhancing efficiency.

#### **6. Error Handling and Retry Mechanism**
- If a push operation fails or there is no internet connection:
  - The agent will retry the data push during the next sync, resuming from the last recorded timestamp.

#### **7. Service Scheduling**
- The service can be scheduled to run periodically via [cron](https://en.wikipedia.org/wiki/Cron).
- The default scheduling is set to every 5 minutes.
