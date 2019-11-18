The FreeCC domain ```freecompilercamp.org``` is managed on GoDaddy. Assume the IP of server hosting FreeCC is ```<aws_ip>```.

# Two Domain Names

List
* mydomain.com for the main entry, used by GitPages, as shown at https://github.com/freeCompilerCamp/freecompilercamp.github.io/blob/master/CNAME
* lab.mydomain.com for PWC, the sandbox terminal using dockers, running on an AWS machine with <aws_ip>. It is forwarded to mydomain.com:5010 

## Point FreeCC domain to ```<aws_ip>```

On the Godaddy website, go to the DNS setting of ```freecompilercamp.org```. Add new records and values
* ```@```, It refers to domains ```freecompilercamp.org```.,  value set to ```<github_ip>```, Type A
  * github IPs have four values. So four entries are needed. 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
* ```www``` ,  this is for ```www.freecompilercamp.org```, value set to ```freecompilercamp.github.io```, Type CNAME, pointing GitPages
* ```lab``` , this is for lab.freecompilercamp.org, used for hosting the PWC engine, value set to ```<aws_ip>```, Type A
* ```.lab``` , value set to ```<aws_ip>```
Keep the rest sections as default values. Save and wait for one hour or more until the entries take effect.

# Setup Forwarding among Domain Names

Essentially we want establish the following forwarding relations 
* maindomain:80 --> domain:5020
* lab:80 -> lab:5010

Check the following wiki page to configure domains and Nginx to forward requests on port 80 to proper ports for FreeCC.
https://github.com/chunhualiao/freeCompilerCamp/wiki/Setup-FreeCC-Domain

The main and PWD servers are wrapped into two docker instances, exposing common ports http(80) and https (443). They also individually expose one special port. 
* ```<pt1>```:  for the PWC sandbox server .  We use port 5010 for the container running the PWC sandbox server

The sandbox, PWC server that uses port 3000, runs in the docker container. When a regular request from port 80 to sandbox is coming, we need first forward that request to the unique port ```<pt1>``` and then pass to the docker port 3000.
To do this, add the following code to Apache configuration, which is located at ```/etc/apache2/sites-available/000-default.conf```.

```
<VirtualHost *:80>
        ServerName lab.freecompilercamp.org
        ProxyPass / http://lab.freecompilercamp.org:5010/
</VirtualHost>
```

So, any access to ```lab.freecompilercamp.org``` will be passed to ```lab.freecompilercamp.org:5010```. Since we have mounted port ```5010``` to docker port 3000 during deployment, all domain setting for PWC server is done.

The main website is hosted by Jekyll, which uses port 4000 by default in the docker container. During deployment, we have assign host port ```5020``` to its docker port 4000. The rest job is to add proper forwarding in the same Apache configuration file above.

```

<VirtualHost *:80> 
        ServerName freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 
````

Restart Apache server to apply the new configuration. Users don't need to handle any special port, they can input the original web address ```freecompilercamp.org``` as usual. The server will automatically forward the requests to proper docker containers. 
