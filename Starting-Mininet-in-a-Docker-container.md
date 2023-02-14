## Starting Mininet in a Docker container:
Run this command on the host or VM with docker installed: <br />
`sudo docker run -it --rm --privileged -e DISPLAY -v /tmp/.X11-unix:/tmp/.x11-unix -v /lib/modules:/lib/modules --name=omnet pmanzoni/mininet-in-a-container`
<br />
## To enter back into the container:
Confirm Omnet container is still running with:
<br />
`sudo docker ps`
<br />
Then run:
<br />
`sudo docker exec -it omnet bash`
