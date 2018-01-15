# This guide is not yet finished!

This guide was empty so I decided to do a small write up of how I released version 1.12 of the website.
When the Ansible configuration is done, this should not be necessary anymore.

Before you start the release procedure, make sure you are on the right release branch and you are up to date!

The first thing that needs to be done is the docker image of the newer version needs to be built. 
This can be done with the following command:  
`docker build -t registry.gitlab.com/thaliawww/concrexit:1.12 .`

This will build the docker image of the current directory name it `registry.gitlab.com/thaliawww/concrexit` and tag it with `1.12`.

After that you should login to the registry:  
`docker login --username thaliawww registry.gitlab.com`

This will prompt you for a password. Please ask a serverconfig member for the password.

When your login succeeds you can push the image:  
`docker push registry.gitlab.com/thaliawww/concrexit:1.12`

At this point you will need to ask someone with root permissions to release it on the server.