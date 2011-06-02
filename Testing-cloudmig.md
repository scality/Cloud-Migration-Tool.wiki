In order to avoid breaking anything within the program, we must test everything thoroughly after each feature addition. This way, one will be able to avoid regressions in the tool. When adding a new feature, this page should be updated in order to offer the tests associated with this new feature.

Here is an exhaustive list (we hope) of the tests to conduct before validating a new feature:

* Migration of a bucket to another (all sizes):
    * without source/destination buckets association
        * on the same account/storage space: computation of name cloudmig-timestamp-bucketname
        * on two different storage spaces:
            * if bucket already exist : computation of name cloudmig-timestamp-bucketname
            * if bucket does not exist : creation of new bucet with same name as the source
    * with source/destination buckets association
        * within the same account (moving a bucket)
        * between two accounts
* Migration of an account to another:
    * with one bucket:
        * without virtual directories
        * with virtual directories
    * with multiple buckets
* Interrupting and resuming a migration
    * Interrupting:
        * with ^C (SIGINT: only signal caught by the tool)
        * with another method (other signal: not caught by the tool)
    * Resuming
* Deleting source data
    * Deletes only the transferred buckets
    * Deletes only the transferred files within the transferred buckets
* Logging
    * Still displays the errors on the standard error output in foreground mode
    * Everything is logged into the given logfile
* Background mode
    * Displays nothing on the standard error output after going into background (after args/config retrieval)
    * Sets the logfile to "cloudmig.log" by default
* Configuration
    * Accepts correctly every (but config, src-profile and dst-profile) equivalent to the command-line arguments
    * Prevents the tool start if source of destination sections were absent/empty