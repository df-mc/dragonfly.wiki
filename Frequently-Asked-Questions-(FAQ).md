## How do you install plugins?
Dragonfly works a bit differently in comparison to other server software. Dragonfly was designed to be used as a library, and there is no plugin API of any sort to load plugins on the go. 

If you're interested in using Dragonfly as a library, check out the development resources.

## I can't join my Dragonfly server?
If you're running your server locally, loopback restrictions may be behind the issue. To remove this limitation, run the following command in Windows PowerShell as an administrator:
```
CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"
```
If you still can't join your server, make sure that the Minecraft version you're running matches the version your Dragonfly server is using. The latest versions of Dragonfly should display the version it was designed for, however older versions do not.

![The latest Dragonfly commit with a message indicating the server version.](https://i.imgur.com/z3ZzKWm.png)

If your server does not display a server version and you instantly disconnect when connecting to it, this may be because your Dragonfly server is outdated in comparison to your client version. In Minecraft version 1.16.210, the RakNet pong format (the data that is sent from a server to show the client MOTDs, player count, and more) was changed which resulted in newer versions instantly rejecting servers that have older pong responses. 

## How do I update my Dragonfly server?

If you're using Dragonfly as a library, you can simply do:
```
go get -u github.com/df-mc/dragonfly
```

This will download the latest Dragonfly tag. If you're targeting a specific commit, try:
```
go get -u github.com/df-mc/dragonfly@commit-hash
```

You can also target a specific tag by using the same command, however replacing the commit-hash with the tag name.