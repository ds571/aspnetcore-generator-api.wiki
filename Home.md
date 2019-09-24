Welcome to the aspnetcore-generator-api wiki!

## Create Private Registry

**In powershell as Admin:** notepad C:\Windows\System32\drivers\etc\hosts  
and in last entry, do: <ip> my-registry  

**Push image to private registry:**  
1. In Docker Daemon, add **my-registry:55000** to Insecure registries.  
2. Verify with **docker info**
  
**Tag Image:**  
docker tag <image_name>/<tag_name> <registry_name>:port/image  

**Example:** 
docker tag aspnetcore/generator:multi my-registry:55000/aspnetcore/generator:multi  

**Push Image:** docker push my-registry:55000/aspnetcore/generator:multi