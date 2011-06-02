Welcome to the Cloud Migration Tool wiki !

The Cloud Migration Tool (cloudmig, for short) is a command-line tool aimed at people who want to change of cloud storage provider (Amazon S3, Rackspace, Scality, etc.). It helps migrating data from one account (and possibly provider) to another, and allows interrupting and resuming the migration. It uses the [Scality Droplet Library](https://github.com/scality/Droplet) for the storage provider abstraction.  
This wiki is aimed at everyone who wishes to either use the tool or participate in its development.

### Current cloudmig features
Currently, the tool offers the following features :  

* Account to Account migration (with or without source/destination bucket associations)
* Bucket to Bucket migration (within the same or different accounts)
* Resuming an interrupted migration from any location (given the same configuration)
* Deleting source data after a successful migration
* Background mode
* Logging into a file

For more informations, please read the manual page provided with the tool.

### Supported storage providers
The supported storage providers depend on the storage providers supported by the [Scality Droplet Library](https://github.com/scality/Droplet).

Currently, the providers supported are :

 * Amazon S3
 * Scality
 * ...

## Contacting us to participate or for help

### Asking for new features
Many features are still to be implemented, and if you find one missing, you are welcome to create an issue on the tracker ! You can consult the planned enchancements on the following link :  
[Cloudmig's planned enhancements](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/issues?labels=enhancement&sort=created&direction=desc&state=open&page=1)  

Please check that an issue does not already exist for a similar feature before creating a new one.


### Finding answers to your questions
A list of frequently asked questions was put together for you, who are searching for help :  
[Frequently Asked Questions](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/FAQ)  


### Taking part in cloudmig's development
If you wish to participate in cloudmig's development, you may want to read the following pages, about what kind of tests should be done to check that nothing broke with your patch :  
[Testing cloudmig](http://github.com/Joacchim/Scality-Cloud-Migration-Tool/wiki/Testing-cloudmig)  
