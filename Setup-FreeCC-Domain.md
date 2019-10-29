The FreeCC domain ```freecompilercamp.org``` is managed on GoDaddy. Assume the IP of server hosting FreeCC is ```<aws_ip>```.

# Three Domain Names

List
* mydomain.com for the main entry, the port 80 is forwarded to classroom.mydomain.com
* classroom.mydomain.com for class room using text tutorials. It is forwarded to IP:5020 OR mydomain.com:5020
* lab.mydomain.com for PWC, the sandbox terminal using dockers. It is forwarded to IP:5010 OR mydomain.com:5010 

You can host them on a single machine or multiple machines.

## Point FreeCC domain to ```<aws_ip>```

On the Godaddy website, go to the DNS setting of ```freecompilercamp.org```. Add new records and values
* ```@```, It refers to domains ```freecompilercamp.org```.,  value set to ```<aws_ip>```, Type A
* ```www``` ,  this is for ```www.freecompilercamp.org```, value set to @, Type A
* ```classroom```, this is fo ```classroom.freecompilercamp.org``` , value set to ```<aws_ip>```, Type A
* ```lab``` , this is for lab.freecompilercamp.org, used for hosting the PWC engine, value set to ```<aws_ip>```, Type A
* ```.lab``` , value set to ```<aws_ip>```
Keep the rest sections as default values. Save and wait for one hour or more until the entries take effect.

# Setup Forwarding among Domain Names

Essentially we want establish the following forwarding relations 
* maindomain:80 --> classroom:5020
* classroom:80 -> classroom: 5020
* lab:80 -> lab:5010

Check the following wiki page to configure domains and Nginx to forward requests on port 80 to proper ports for FreeCC.
https://github.com/chunhualiao/freeCompilerCamp/wiki/Setup-FreeCC-Domain

The main and PWD servers are wrapped into two docker instances, exposing common ports http(80) and https (443). They also individually expose one special port. 
* ```<pt1>```:  for the PWC sandbox server .  We use port 5010 for the container running the PWC sandbox server
* ```<pt2>```:  for the main website . We use port 5020 for the container hosting the main website. 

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
        ProxyPreserveHost On
        ServerName classroom.freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
        ProxyPassReverse / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 

<VirtualHost *:80> 
        ServerName www.freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 

<VirtualHost *:80> 
        ServerName freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 
````

The subdomain ```classroom``` is used for flexibility. In the future, after applying the user account system a new landing page with authorization might be inserted before the classroom interface. That landing page would use the root domain ```freecompilercamp.org``` and direct user to the ```classroom.freecompilercamp.org``` after logging in.

Restart Apache server to apply the new configuration. Users don't need to handle any special port, they can input the original web address ```freecompilercamp.org``` as usual. The server will automatically forward the requests to proper docker containers. 
