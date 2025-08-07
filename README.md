# docker
This is a project to learn docker & Kubernetes from @maxschwarzmueller's udemy course 

- 06.08.2025: Ran first docker container on local host 3000.
- 07.08.2025:
  - ran pre-built node image
  - built and ran a custom image
  - attached & detached containers
  - interative container with -i -t flags
  - rm and rmi commands
  - --rm flag to automatically remove containers on stop
  - docker image inspect command
  - --name string flag to assign names to containers
  - -t to add tag for images
  
## Important commands
- stop all running containes `docker stop $(docker ps -q)`
- remove all containers `docker rm $(docker ps -a -q)`
- remove all stopped containers `docker container prune`
- remove all Docker images `docker rmi $(docker images -a -q)`
- complete cleanup of everything Docker-related (containers, images, volumes, and networks) `docker system prune --all --volumes`

## Notes
- when not include the -p flag, the app is only accessible from within the container itself. 