1.Job client submit and query the results after submit jobs
Following are the important interfaces:

Client<-->ResourceManager

By using YarnClient objects.

ApplicationMaster<-->ResourceManager

By using AMRMClientAsync objects, handling events asynchronously by AMRMClientAsync.CallbackHandler

ApplicationMaster<-->NodeManager

Launch containers. Communicate with NodeManagers by using NMClientAsync objects, handling container events by NMClientAsync.CallbackHandler

http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/WritingYarnApplications.html
http://hadoop.apache.org/docs/current/api/