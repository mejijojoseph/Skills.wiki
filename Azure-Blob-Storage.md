# _** Azure Blob Service provides scalable and efficient storage for unstructured data like text files, images, videos, and documents.**_

Here's how it functions:

**Unique Address**: Each storage account provides a globally unique namespace and unique URL for every container, file share, queues and tables (e.g., http://<StorageAccountName>.blob.core.windows.net) to access objects.

**Blob Types**: Supports block blobs (large files), append blobs (log data), and page blobs (random-access).

**Access Levels**:
**Private**: No anonymous access; only authorized requests are allowed.
**Blob**: Blobs can be read anonymously, but the container cannot be listed.
**Container**: Both container and blobs are accessible anonymously; blob lists can also be retrieved.

# _**Azure Blob Storage Access Tiers enable cost optimization by classifying data based on access patterns:**_

**Hot Tier**: For frequently accessed data, offering low access latency but higher storage costs.

**Cool Tier**: For infrequently accessed data, providing lower storage costs and higher access charges. Requires a minimum storage duration of 30 days.

**Cold Tier**: For rarely accessed data requiring low-cost storage with moderate access latency. Offers a balance between cost and performance, with a minimum storage duration of 90 days.

**Archive Tier**: For rarely accessed data requiring flexible retrieval times. It offers the lowest storage cost but the highest access charges. Requires a minimum storage duration of 180 days.

Azure Blob Storage Access Tiers enable cost optimization by aligning data storage with access frequency and retention needs. For example, if a blob is moved to the Cool Tier and deleted after 20 days, it incurs a penalty for the remaining 10 days due to the 30-day minimum storage duration. Similarly, moving data to the Cold Tier or Archive Tier before their respective minimum durations (90 days for Cold, 180 days for Archive) will result in penalties for the unused portion of the minimum retention period.