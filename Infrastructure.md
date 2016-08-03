# Introduction

WRIO-InternetOS is hosted on several servers: static files – on S3, GitHub; NodeJS applications – on AWS EC2. Each application can have static files on S3, and a dynamic NodeJS back-end.
***

# Static Files: 

## Domain [wrioos.com](wrioos.com) hosted on S3.

Content of repositories specified below is copied to volume S3 during the deploy using Travis

### Directories Structure

**wrioos.com/** - the content is copied from [https://github.com/webRunes/WRIO-InternetOS](https://github.com/webRunes/WRIO-InternetOS)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Chess-WRIO-Game/** [https://github.com/webRunes/Chess-WRIO-Game](https://github.com/webRunes/Chess-WRIO-Game)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Core-WRIO-App/** [https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Default-WRIO-Theme/**  [https://github.com/webRunes/Default-WRIO-Theme](https://github.com/webRunes/Default-WRIO-Theme)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Core-WRIO-App/** [https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Login-WRIO-App/** [https://github.com/webRunes/Login-WRIO-App](https://github.com/webRunes/Login-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Storage-WRIO-App** [https://github.com/webRunes/Storage-WRIO-App](https://github.com/webRunes/Storage-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Titter-WRIO-App** [https://github.com/webRunes/Titter-WRIO-App](https://github.com/webRunes/Tittere-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/Plus-WRIO-App** [https://github.com/webRunes/Plus-WRIO-App](https://github.com/webRunes/Plus-WRIO-App)  
&nbsp;&nbsp;&nbsp;&nbsp;**wrioos.com/webGold-WRIO-App/** [https://github.com/webRunes/webGold-WRIO-App](https://github.com/webRunes/webGold-WRIO-App)  

## [default.wrioos.com](default.wrioos.com) - default css theme
Static files are hosted at [https://github.com/webRunes/Default-WRIO-Theme](https://github.com/webRunes/Default-WRIO-Theme)

## [webrunes.com](webrunes.com) hub
Static files are located at gh-pages [https://github.com/webRunes/webrunes.com-WRIO-Hub](https://github.com/webRunes/webrunes.com-WRIO-Hub)

# NodeJS Applications

All NodeJS applications are hosted on AWS EC2 server and run within Docker containers. There is a Dockerfile in each repository root that sets the sequence of container building. After a commit to the repository the container is automatically deployed through docker hub

### [chess.wrioos.com](chess.wrioos.com) 
[https://github.com/webRunes/Chess-WRIO-Game](https://github.com/webRunes/Chess-WRIO-Game)  

### [core.wrioos.com](core.wrioos.com) 
[https://github.com/webRunes/Core-WRIO-App](https://github.com/webRunes/Core-WRIO-App)  

### [login.wrioos.com](login.wrioos.com)
[https://github.com/webRunes/Login-WRIO-App](https://github.com/webRunes/Login-WRIO-App)

### [storage.wrioos.com](storage.wrioos.com)
[https://github.com/webRunes/Storage-WRIO-App](https://github.com/webRunes/Storage-WRIO-App)

### [titter.wrioos.com](titter.wrioos.com) 
[https://github.com/webRunes/Titter-WRIO-App](https://github.com/webRunes/Login-WRIO-App)

### [webgold.wrioos.com](webgold.wrioos.com) 
[https://github.com/webRunes/webGold-WRIO-App](https://github.com/webRunes/webGold-WRIO-App)
