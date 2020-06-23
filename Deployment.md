# Deploy your node app

_Saskia Pool worked on this topic_

Deploying a node app means that you use an online server to run your node app on, instead of using your own server as localhost. This way, everyone can see and use the node app you made, online.

There are three ways of deploying your node app:

1. IaaS
2. PaaS
3. SaaS 

The first one (IaaS), which stands for Infrastructure as a Service, are websites like Google cloud, where you can store your data. In this deployment service, you will are able to manage:
- The application itself
- Runtimes
- Security and integration
- Databases

The second one (PaaS), which stands for Platform as a Service, is a platform where you can develop, run and manage your node app. Deploying via PaaS is known to be easier, because you do not have to worry about you servers etc. PaaS will do this for you. In this deployment service you will only be able to manage your application, because the PaaS will manage the rest for you. 

The third one (SaaS), which stands for Software as a Service, will not let you manage anything. It is all managed by the deployment service itself. This service comes in handy if a bussiness wants to change to cloud-based email etc. 

I want to try out a few ways to try out deploying and I will write down what I found out about these services below:

## Heroku

- You can deploy straight from git, Github and other systems
- Manage the app through a dashboard
- Heroku really focusses on developers
- With the free version there can only be 1 worker, but 1 to 5 team members
- Free version is ideal for experimenting
- Has its own CLI (command line interface)

## Glitch

- You can use Github to deploy
- Clone your Github repo straight into Glitch and your app is deployed
- Can write code in Glitch
- Get your own custom domain (with .glitch behind your project name)

## Vercel

For my own feature I used vercel as deployment service. This was really easy to use and I only had to connect my repository to vercel. After I did that, I could deploy my feature easily and now everyone on the web can see it on this link: [Saskia's individual feature](https://meal-match.saskiapool.now.sh/). 
- You can use github to deploy
- It is free
- Deploys automatically when something changes on your master branch

# .env files

To deploy your app, you probably need your database as well, but you do not want to give your secret database information (like password, email etc.) to the world. This is where .env files come in handy.  

.Env files are secret files, which will not be shown on Github or any other developer platform. EnV stands for environment variables. 

In this file, you will put stuff like your `DB_NAME` and `DB_PSW`, you do not want these files to be public. By using a .env file, you can still get information in your database, without your secret stuff being public. 

An easy way to make your .env file readable is the npm package dotenv. 

Other things you can put in your .env file are:

- `API-KEY`
- `DB_NAME`
- `DB_PSW`
- `DB_HOST`
- `SECRET` 
- `DB_USER`
- `HTTP_PORT`

You better not upload your .env file to Github, because all your app secrets are in there. But how do you deploy your app without using the .env file? 

I tried this out with the deployment service our team is using, heroku. It worked like this:

1. Go to the settings of your app dashboard
2. Look for convig vars
3. Click on reveal config vars
4. Fill in the form 
5. You are done! 

# Conclusion and how did we deploy our node.js app?

By doing research about the deployment services and .env files, I found out that Heroku is the most known deployment service. Also, Sam used heroku for his own feature and recommended that service for our app as well. The last thing that I thought was really nice about heroku was that it has its own CLI. Because of project I used the command line a lot and was already familiar with some commands. This made Heroku the best choice for our node.js app.

This is how we managed to deploy our app:

1. Saskia chose the topic to deploy node.js app and .env files.
2. Saskia did research on different deployment services.
3. During this, we filled our repo with our [code](https://github.com/Vuurvos1/projectTechGroup) 
4. Team MoffelMatch (Sam, Saskia & Simon) chose to use Heroku.
5. Saskia forked the repo to her own github profile.
6. Saskia merged the forked repo into the master branch.
7. Saskia connected her Github account to Heroku.
8. Saskia connected the right repository to Heroku.
9. Repository was connected to Heroku, but it did not work yet?
10. Aha forgot to add the .env information.
11. Go to the settings, config vars, reveal config vars, fill in the form and added the .env information that was missing.
12. Now the app works, it is deployed yay! 
13. You can click on [this](https://moffelmatch.herokuapp.com/), to go to the app.  

### Bronnen:

The Coding Train. (2019). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20

Heroku. (z.d.). Cloud Application Platform | Heroku. Geraadpleegd op 11 juni 2020, van https://www.heroku.com/

Glitch. (z.d.). Glitch-deploy. Geraadpleegd op 23 juni 2020, van https://glitch.com/%7Eglitch-deploy

Vercel. (z.d.). Develop. Preview. Ship. –. Geraadpleegd op 23 juni 2020, van https://vercel.com/home

Holland, B. (2019, 5 augustus). Here’s how you can actually use Node environment variables. Geraadpleegd op 23 juni 2020, van https://www.freecodecamp.org/news/heres-how-you-can-actually-use-node-environment-variables-8fdf98f53a0a/

MDN contributors. (2020, 28 april). Express Tutorial Part 7: Deploying to production. Geraadpleegd op 23 juni 2020, van https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/deployment

J. (2017, 4 juni). IaaS, PaaS, SaaS and Cloud Deployment Models – Example Use Cases. Geraadpleegd op 23 juni 2020, van https://www.joe0.com/2017/06/04/iaas-paas-saas-and-cloud-deployment-models-example-use-cases/