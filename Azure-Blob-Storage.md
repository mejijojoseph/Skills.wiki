Azure Blob Storage Access Tiers enable cost optimization by classifying data based on access patterns:

**Hot Tier**: For frequently accessed data, offering low access latency but higher storage costs.

**Cool Tier**: For infrequently accessed data, providing lower storage costs and higher access charges. Requires a minimum storage duration of 30 days.

**Cold Tier**: For rarely accessed data requiring low-cost storage with moderate access latency. Offers a balance between cost and performance, with a minimum storage duration of 90 days.

**Archive Tier**: For rarely accessed data requiring flexible retrieval times. It offers the lowest storage cost but the highest access charges. Requires a minimum storage duration of 180 days.

Azure Blob Storage Access Tiers enable cost optimization by aligning data storage with access frequency and retention needs. For example, if a blob is moved to the Cool Tier and deleted after 20 days, it incurs a penalty for the remaining 10 days due to the 30-day minimum storage duration. Similarly, moving data to the Cold Tier or Archive Tier before their respective minimum durations (90 days for Cold, 180 days for Archive) will result in penalties for the unused portion of the minimum retention period.