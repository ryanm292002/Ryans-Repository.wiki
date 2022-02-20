![image](https://user-images.githubusercontent.com/71150667/154864264-64d6787c-c43e-4d39-83a8-7c910381d12a.png)


Handbrake is an open source video transcoding tool thats been made into a docker container, it has both GUI and CLI functionality.

Functions of Handbrake:
- converting media into different formats
- cropping and resizing video
- restoring/fixing bad video quality
- many other features whether it be subtitles, sound settings or other video settings


Sources of what I used to install handbrake:

-https://github.com/jlesage/docker-handbrake
-https://handbrake.fr/docs/en/latest/cli/command-line-reference.html

# Steps to successfully install and use handbrake on a Ubuntu device 
(starting with GUI first then at the end will be the steps to install the Handbrake CLI interface)

1. Make sure everything on the docker device is working fine, connections, docker is installed and working how it's supposed to

(run this command, which will gather the handbrake data needed to start)
2. docker pull jlesage/handbrake

3. From your home directory you change directories (cd) into /docker/appdata/handbrake
this is where you make the docker-compose.yml file 

4. The docker compose file can be found here (cp 