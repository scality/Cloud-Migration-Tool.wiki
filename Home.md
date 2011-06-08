### Welcome to the Cloud Migration Tool Wiki

The Cloud Migration Tool (cloudmig, for short) is a command-line tool for migrating data from one cloud storage account to another, or from one cloud storage provider (such as Amazon S3, Rackspace, or Scality) to another. It uses the [Scality Droplet Library](https://github.com/scality/Droplet) for the storage provider abstraction. 

This wiki is open to anyone who wants to use the tool or participate in its development.

### Current cloudmig features
The cloudmig tool offers the following features:  

* Account-to-account migration with or without source/destination bucket associations
* Bucket-to-bucket migration within the same or in different accounts
* Ability to resume an interrupted migration from any location (given the same configuration)
* Ability to delete source data after a successful migration
* Background mode
* Logging to a file

For more information, see the manual page provided with the cloudmig tool.

### Supported storage providers
The cloudmig tool works with all storage providers supported by the [Scality Droplet Library](https://github.com/scality/Droplet).

Currently, the supported providers are:

 * Amazon S3
 * Scality
 * ...

## Enhancement requests, questions, and development participation
### Requesting new features
Many features are yet to be implemented. Planned enchancements are listed on  
[Cloudmig's planned enhancements](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/issues?labels=enhancement&sort=created&direction=desc&state=open&page=1). If a feature that you require is not listed or implemented, you can create an issue for the enhancement on the [tracker](https://github.com/Joacchim/Scality-Cloud-Migration-Tool/issues/).
 
### Finding answers to your questions
A list of frequently asked questions was put together for you, who are searching for help :  
[Frequently Asked Questions](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/FAQ)  

### Taking part in cloudmig tool development
If you participate in cloudmig's development, please make sure that nothing breaks with any patch that you implement. 
[Testing cloudmig](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/Testing-cloudmig)  describes the kind of tests to be performed before uploading a new patch.
