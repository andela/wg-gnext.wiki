### # Edited by baron and flavia

# 1. What is Pootle?

Pootle is an open source translation service that allows its projects an easy / cooperated 
way to localize(translate) their products. It currently supports more than 40 languages & 
counting - it also has a huge community of translators that contribute to the localization 
of projects.

# 2. Setting Up Pootle

Let's setup the pootle server to start on our translations by following the instructions below:

## 1. Setup the requirements { Redis Server }

Follow the link below for easy set up of redis

https://medium.com/@petehouston/install-and-config-redis-on-mac-os-x-via-homebrew-eb8df9a4f298

## 2. Create a directory `{mkdir pootle}` where we will setup our virtual env

- setup the virtual env and activate it pootle supports python version = 2.*
- Install pootle with all its dependencies using  
`pip install --pre --process-dependency-links --upgrade Pootle`
- Initialize pootle to create a config file using 
`pootle init`

## 3. Run an RQ Worker

- In a different terminal using the same virtual env, run an rq worker 
`pootle rqworker &`

## 4. Populate the Pootle Db

- `pootle migrate`
- `pootle initdb` - this initialises the database

## 5. Create a super user

- create a superuser to manage the pootle server using 
- `pootle createsuperuser`
- verify the user to start accessing the server using 
- `pootle verify_user admin`

## 6. Run The server

- Start and run the pootle server using this command 
- `pootle runserver --insecure`
- For more Info Follow - [Link](http://docs.translatehouse.org/projects/pootle/en/stable-2.8.x/server/installation.html#installation)

## 7. Create a project

- By now you have logged in and viewed most of the pootle functionality.

- Follow this guide to add your django application to the pootle server 
for translations - [Guide](http://docs.translatehouse.org/projects/pootle/en/stable-2.8.x/server/project_setup.html)

- At the point of setting the project settings/details 
- ensure that your Pootle setup has the very same entry options as the ones 
in the provided documentation. if they aren't consider installing again making sure 
you have installed the right Pootle (2.9) version.

Below is an example of some of the entries to make...

- File type => Gettext PO

- project Tree style => Django style

- path/url => ~/Users/code/wger point to your django project

- the rest of the settings are probably just fine

- Update the Pootle stores using 
- `pootle update_stores --project=your-project-name`

- To update Pootle translations in the database 
- `pootle update_stores --project=you-project-name --language=templates`
