In order to complement the help the manpages provide, the following are frequently asked questions about the [cloudmig](https://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/Home/_edit) tool. If you do not find an answer to your questions here, do not hesitate to create an issue on the [tracker](https://github.com/Joacchim/Scality-Cloud-Migration-Tool/issues/)!

### Why is my migrated bucket named cloudmig-12332874-bucketname?

When the tool cannot create or use a destination bucket with the same name as the source, it creates a computed name. This name contains the name of the tool, the timestamp at creation time, and the original name of the source bucket. If you need a specific destination bucket name, use the --buckets options, formatted as described on the manual page.