## Past Issues

_earlier issues aside from github issues is not documented_  

Tasks not done in time - _12/11/18_  
> * Connect with Firebase real-time database - postponed to finish on the end of next sprint (_18/11/18_) due to
technical complication and high learning curve for task assignee
> * Freshwater integration with Saltwater - can now updated component when receive message but still can not send message from the web interface

Hotfix with careless code review - _13/11/18_  
> [#34 Hotfix deployment overwrite image](https://github.com/wisaTong/Saltwater/pull/34)  
> We missed that we didn't change version in `build.sbt` from `latest` to `0.3.2-SNAPSHOT` so it crash our deployed web page while trying to overwrite docker image of existing one