This page lists frequently asked questions about the [cloudmig](https://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/Home) tool. If you do not find an answer to your questions here or in the manpages for the tool, do not hesitate to create an issue on the [tracker](https://github.com/Joacchim/Scality-Cloud-Migration-Tool/issues/)!

### How can I check the status of an interrupted migration ?

The status files are written as a JSON format, and written in cleartext. If you really have to, you can check the status of the file through the JSON files present in the status storage.

### Where is my original "testfile" in the destination of a migration ?

The tool currently overwrites any file present in the destination, with the associated file from the source location, as long as both paths are similar. If this did happen, you may have lost some data.

### What are the names of the files and directories within the status storage ?

Those names are actually the paths (in the form bucket:/path/to/base) that are to be migrated from the source account, which are URL-encoded, in order to avoid any conflict related to the presence of a '/' delimiter in the given prefix path. First, the directory or bucket is named after the source and the destination hosts, concatenated with periods.
A few files can be around in that directory:
    * .cloudmig - The global status file, referencing a rough status for all buckets migrated between the same source and destination accounts.
    * The Bucket Status files, in json format, named after the url-encoded source path to migrate ( _url\_encode(bucket:/path/to/base/)_ )
    * The Bucket Status directory, named after the url-encoded source path to migrate ( _url\_encode(bucket:/path/to/base/)_ ). This directory can contain json files for ongoing bigfile migrations.
        * Temporary File Transfer status, in json format, named after the file's index within the Bucket Status file.

For instance, if we were migrating data from a POSIX setup to another POSIX path, we would get the following files:
    * Status Storage's Bucket/Directory name: cloudmig.local_posix.to.local_posix
    * Status Bucket File: "%00%3a%2f.json", the result of url_encode(":/home/user")+".json"
    * Status Bucket directory: "%00%3a%2f", the result of url_encode(":/home/user")
        * Temporary Status file in Status Bucket directorym named after its index within the Bucket Status file: "%00%3a%2f/0.json"

### Can I migrate a whole account at once, using cloudmig ?

Yes you can, although you will have to provide explicitly the names of all buckets from your source account, as we sadly do not support yet the full-account migration.