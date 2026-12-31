
# How to Access an Angular Container Terminal Using Docker Desktop
This guide explains how to access a running Angular container using Docker Desktop. You can execute Linux commands, inspect project files, and troubleshoot your application.

## Go the the Containers Tab
<img src="./Access_Container_Terminal_media/media/container-list.png" style="width=6.924116360454943in;height=2.4311373578302713in" />

To see your running Docker containers:

```bash
docker ps
```

To see all containers, including stopped ones:

```bash
docker ps -a
```

Other useful commands (replace <container> with its name or ID):

```
CONTAINER ID   IMAGE                        COMMAND                  CREATED         STATUS              PORTS                                         NAMES
3976ab99b2ff   my-angular-app-angular-app   "docker-entrypoint.s…"   2 minutes ago   Up About a minute   0.0.0.0:4200->4200/tcp, [::]:4200->4200/tcp   angular-app
```

## Open the Terminal
<img src="./Access_Container_Terminal_media/media/open-in-termial.png" style="width:6.87295384951881in;height:2.413173665791776in" />

## Executes Linix Commands
<img src="./Access_Container_Terminal_media/media/file-systems.png" style="width:6.821791338582677in;height:2.395209973753281in" />



## Common Linux Commands

| Command            | Description                                           |
| ------------------ | ----------------------------------------------------- |
| `pwd`              | Display the current working directory.                |
| `ls`               | List files and directories.                           |
| `ls -la`           | List all files, including hidden files, with details. |
| `cd app`           | Navigate to the app directory.                        |
| `cd ..`            | Move up one directory.                                |
| `mkdir test`       | Create a directory named test.                        |
| `cat package.json` | Display the contents of package.json.                 |
| `node --version`   | Display the Node.js version.                          |
| `npm --version`    | Display the npm version.                              |
| `ng version`       | Display Angular CLI information.                      |
| `exit`             | Exit the container terminal.                          |



[README](./../../README.md)
