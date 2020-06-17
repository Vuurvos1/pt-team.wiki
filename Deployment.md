# Deploy your node app

_Saskia Pool worked on this topic_

Deploying a node app means that you use an online server to run your node app on, instead of using your own server as localhost. This way, everyone can see and use the node app you made, online.

There are two ways of deploying your node app:

1. deploy services
2. PaaS

The first one (deploy services) are websites like Google cloud, where you can store your data. For example google cloud reads your code and shows it to the world wide web ;).

The second one (PaaS), which stands for Platform as a Service, is a platform where you can develop, run and manage your node app.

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

# .env files

.Env files are secret files, which will not be shown on Github or any other developer platform. EnV stands for environment variables.

### Bronnen:

The Coding Train. (2019). 3.5 Web Application Deployment (Glitch and Heroku) - Working with Data and APIs in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Rz886HkV1j4&list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X&index=20

Heroku. (z.d.). Cloud Application Platform | Heroku. Geraadpleegd op 11 juni 2020, van https://www.heroku.com/
