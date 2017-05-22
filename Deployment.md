### Server Setup 

`Install required Softwares(Ubuntu16.04 AWS)`
- Install [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)  
- Install [Nodejs](https://www.liquidweb.com/kb/how-to-install-nvm-node-version-manager-for-node-js-on-ubuntu-14-04-lts/)  
- Install Nginx 
    > sudo apt-get install nginx

- Get The Application
    > git clone https://github.com/AkashBabu/NearBy.git ~/

<hr/>

### Production Deployment
`Get The libraries`
> cd ${WORKSPACE_ROOT}  
> git pull origin master 
> npm run install-prod-dep  

Edit config/config.js and change env: "PROD" 
> npm run init-prod

`Continuous Integeration(CI)`  
*Steps followed here are w.r.t Git WebHooks. For a stronger CI, I would recommend to go with Jenkins or Docker build.*

* nano ${WORKSPACE_ROOT}/config/config.js
    * Edit deploy.webhook.secret to some confidential random String
    * Edit deploy.webhook.port to the required port (Open to public access)
    * Edit deploy.webhook.event to capture the required event (format event:reponame:ref)
* nano ${WORKSPACE_ROOT}/deploy/updateAndDeploy.sh
    * Add the WORKSPACE_ROOT folder in the first line
* Execute the following commands
    > cd ${WORKSPACE_ROOT}/deploy  
    > sudo chmod 0777 ./updateAndDeploy.sh  
    > pm2 start webHookServer.js --name WebHookServer
* Create a WebHook in github (Use the port and secret mentioned in config/config.js file)

`Startup Script`
> pm2 save  
> pm2 startup    

**Then follow the instructions on the screen

`Proxy Server Setup`
> sudo mv /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bkup  
> sudo cp ${WORKSPACE_ROOT}/nginx.conf /etc/nginx/  
> sudo nginx -t  
> sudo service nginx restart  

**If Required you can change the configurations in nginx.conf to serve on different port or setup https configurations

<hr/>