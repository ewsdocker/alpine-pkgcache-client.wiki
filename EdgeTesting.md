### Bleeding-edge Testing  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **3.10.1** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/alpine-pkgcache-client:edge**  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **3.10.1**.

    docker pull ewsdocker/alpine-pkgcache-client:edge
    docker tag ewsdocker/alpine-pkgcache-client:edge ewsdocker/alpine-pkgcache-client:3.10.1
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/alpine-pkgcache-client-3.10.1:/root \
               --name=alpine-pkgcache-client-3.10.1 \
           ewsdocker/alpine-pkgcache-client:3.10.1 lms-setup-alpine  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/alpine-pkgcache-client:3.10.1  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/alpine-pkgcache-client-3.10.1  

</ul>  


____  

[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;PREVIOUS](https://github.com/ewsdocker/alpine-pkgcache-client/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/alpine-pkgcache-client/wiki/DockerTags)  
