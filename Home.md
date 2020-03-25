* Look into docker containers listening on port 2375/2376

* docker inspect --format='{{.HostConfig.Isolation}}' [container_name]
  -> If the output from this is "process" it might be worth mentioning.

* Check for volume mounts, and if we can mount any folders like C:\ inside

* Check permissions at:
* * C:/Windows/System32/containers (.def files here can change the security configuration of the container)  
* * C:\ProgramData\Docker\config\daemon.json has the docker daemon configuration so permissions here are very important
* * C:\Windows\System32\containers\wsc.def contains the settings of what containers can access, such as allowing a container to access a USB port for dongle access. This file applies those changes to all containers running on a host

 -> Dangerous commands being used: E.g. Invoke-WebRequest