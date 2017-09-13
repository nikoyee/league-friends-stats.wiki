## Introduction
I am assuming that Node is already installed and we are inside a local app directory that is a skeleton for a node app. We also want to install our modules inside our local node_modules folder.

## Install
npm install pg --save  
npm install pg-hstore --save  
npm install sequelize --save  
npm install sequelize-cli --save  
  
> --save vs -g  
--save will install inside our local node_modules folder and also add to our local package.json dependencies file  
-g will install inside the global node_modules folder  

## What am i installing ?
* npm install pg ([link](https://www.npmjs.com/package/pg))  
    * pg is the postgres client for node. it supports connection pooling, which is a feature we want for our api service.
connection pooling allows for multiple users to have access to our database. We are providing these users a single (1) reusable connection that will be used in our connection pool.  

* npm install pg-hstore ([link](https://www.npmjs.com/package/pg-hstore))  
    * pg-hstore serializes/deserializes the JSON data.  

* npm install sequelize ([link](https://www.npmjs.com/package/sequelize))  
    * sequelize is an ORM for PostgreSQL. ORMs make life easier because we don’t have to write raw SQL anymore. This application does not need SQL optimization for its purpose so we do not have to worry about the overhead of high level frameworks.  

* npm install sequelize-cli ([link](https://www.npmjs.com/package/sequelize-cli))  
    * sequelize-cli has commands such as db:seed and db:migrate that will help us with with building our application.  

## Configuration
We need to set up a file that will connect with our database. ([link](https://node-postgres.com/features/connecting#programmatic))  
Then we can expose our single connection to our application and just require it in a case by case basis.  

## Examples


