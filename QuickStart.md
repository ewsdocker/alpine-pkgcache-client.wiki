## Quick Start

The information on this page has been designed to get the **ewsdocker/alpine-pkgcache-client** container built as quickly as possible.  

____  

### Installing ewsdocker/alpine-pkgcache-client  

The following scripts will download the selected **ewsdocker/alpine-pkgcache-client** image, create a container, setup and populate the directory structures, and create the execution script(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory.  
____  
**ewsdocker/alpine-pkgcache-client:latest**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION=latest \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/alpine-pkgcache-client-latest:/root \
               --name=alpine-pkgcache-client-latest \
           ewsdocker/alpine-pkgcache-client:latest lms-setup-alpine  

____  
**ewsdocker/alpine-pkgcache-client:3.10.0**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/alpine-pkgcache-client-3.10.0:/root \
               --name=alpine-pkgcache-client-3.10.0 \
           ewsdocker/alpine-pkgcache-client:3.10.0 lms-setup-alpine  

____  
Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root<br>&nbsp;</td>
   <td>~/.config/docker/alpine-pkgcache-client-3.10.0 or<br>
       ~/.config/docker/alpine-pkgcache-client-latest
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  

<ul>
<table border=1>
 <thead>
  <tr>
   <th width=25%>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td>set to the same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>

  <tr>
   <td>LMSBUILD_VERSION</td>
   <td>Required if a re-tagged version is being installed<br><b><u>For Example</u>:</b><br>&nbsp;&nbsp;<b>docker tag ewsdocker/alpine-pkgcache-client:3.10.0 ewsdocker/alpine-pkgcache-client:latest</b>.<br>Set to the value of the new <b>docker tag</b><br>&nbsp;&nbsp;e.g. - <b>-e LMSBUILD_VERSION=latest</b>.</td>
  </tr>

 </tbody>
</table>
</ul>  

____  
### Running the installed scripts

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

 - the execution scripts have been copied to **~/bin**;  
 - the associated **alpine-pkgcache-client-"version"** execution script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names.  

____  
**ewsdocker/alpine-pkgcache-client:latest**
  
The following _docker run_ command creates and starts a client container. It is automatically installed by the _lms-setup-alpine_ script, above:

    docker run -it \
               --rm \
               --network=pkgnet \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace-alpine-pkgcache-client-latest:/workspace \
               --mount source=pkgcache,target=/pkgcache \
               --name=alpine-pkgcache-client-latest \
           ewsdocker/alpine-pkgcache-client:latest  

To create and run the container, enter the following command on the console command-line:

    ~/.local/bin/alpine-pkgcache-client-latest  

____  
**ewsdocker/alpine-pkgcache-client:3.10.0**
  
The following _docker run_ command creates and starts a client container. It is automatically installed by the _lms-setup-alpine_ script, above:

    docker run -it \
               --rm \
               --network=pkgnet \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace-alpine-pkgcache-client-3.10.0:/workspace \
               --mount source=pkgcache,target=/pkgcache \
               --name=alpine-pkgcache-client-3.10.0 \
           ewsdocker/alpine-pkgcache-client:3.10.0  

To create and run the container, enter the following command on the console command-line:

    ~/.local/bin/alpine-pkgcache-client-3.10.0  

____  
#### Exiting the Interactive Shell

The interactive shell may be exited by entering **exit** at the _bash_ prompt, or running the following command from the docker host running the container  

    docker stop alpine-pkgcache-client-3.10.0   

or  

    docker stop alpine-pkgcache-client-latest  

The following messages will be output:  

    exit
    Shut down

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;PREVIOUS](https://github.com/ewsdocker/alpine-pkgcache-client/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/alpine-pkgcache-client/wiki/EdgeTesting)  
