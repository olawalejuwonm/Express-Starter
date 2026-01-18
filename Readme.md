Awesome Template for Bootstrapping Nodejs Express API.
Follows a domain driven architecture

📖 **[View Detailed Architecture Documentation](./ARCHITECTURE.md)**

# Features
- TEMPLATE GENERATOR
- Auth Setup
- Swagger Auto Config
- Notifications
- User Profile


#TODO
- Don't allow previous password usage
- Lock account for multiple attempts
- Upload route for each feature
- Update plop to include creating subModule
- plop file should be feature.controller and the service should be createFeature etc
- Update the swagger definition to use startcase for naming the endpoint so it can reflect well on bump and other imported site
- Add eslint
- Implement https://www.npmjs.com/package/mongoose-delete on User service
- Add href to documentation of the 5 generated endpoint
- Remove all unused libraries
- Add optional() to DTO by default
- Check cyber sec PR
- Make compatible with ESM
- Publish mongoose id validator
- Publish swagger micro module
- Publish mongoose docs

## To start
- Delete unused code
- Rename globally
- Add bump sh
- Reneame in .env
- Change db
- Change Port
- npx dotenv-vault@latest new
- npx npm-check-updates -i --format group
- yarn check


## Installation
Note: This is a work in progress. The following instructions are not complete.
To install the server, you need to have a working installation of [Node.js](https://nodejs.org/en/). Then, clone this repository and run `yarn install` in the root directory of the project. This will install all the dependencies.


## Running the Server

To run the server, run `yarn dev` in the root directory of the project. This will start the server on the port specified in the environment variable `PORT`, or port 8080 if `PORT` is not set. To build, run `yarn build`.

## Running the Tests

To run the tests, run `yarn test` in the root directory of the project. This will run all the tests in the `test` directory.

## Services Used

This project uses the following services:

- [Travis CI](https://travis-ci.org/) for continuous integration
- [Coveralls](https://coveralls.io/) for test coverage
- [Code Climate](https://codeclimate.com/) for code quality
- [Heroku](https://www.heroku.com/) for deployment
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) for database
- [Mongoose](https://mongoosejs.com/) for database modeling
- [Jest](https://jestjs.io/) for testing
- [ESLint](https://eslint.org/) for linting
- [Prettier](https://prettier.io/) for code formatting
- [Babel](https://babeljs.io/) for transpiling
- [Nodemon](https://nodemon.io/) for development
- [Yarn](https://yarnpkg.com/) for package management
- [Express](https://expressjs.com/) for web framework
- [Cloudinary](https://cloudinary.com/) for image hosting
- [SendGrid](https://sendgrid.com/) for email sending
- [JSON Web Token](https://jwt.io/) for authentication
- [Bcrypt](https://www.npmjs.com/package/bcrypt) for password hashing
- [Multer](https://www.npmjs.com/package/multer) for file uploads
- [Morgan](https://www.npmjs.com/package/morgan) for logging
- [Helmet](https://www.npmjs.com/package/helmet) for security
- [Dotenv](https://www.npmjs.com/package/dotenv) for environment variables
- [Joi](https://www.npmjs.com/package/joi) for validation
- [Lodash](https://www.npmjs.com/package/lodash) for utility functions
- [Faker](https://www.npmjs.com/package/faker) for fake data
- [Nodemailer](https://www.npmjs.com/package/nodemailer) for email sending

## Requirements

To use this project, you will need the following:

- [Node.js](https://nodejs.org/en/)
- [MongoDB](https://www.mongodb.com/)
- [Redis](https://redis.io/)
- [RabbitMQ](https://www.rabbitmq.com/)
- [Git](https://git-scm.com/)
- [Yarn](https://yarnpkg.com/en/)
- [PM2](http://pm2.keymetrics.io/)
- [Nginx](https://www.nginx.com/)
- [Certbot](https://certbot.eff.org/)
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker Machine](https://docs.docker.com/machine/)
- [Docker Swarm](https://docs.docker.com/engine/swarm/)
- [Docker Stack](https://docs.docker.com/engine/reference/commandline/stack/)
- [Docker Secrets](https://docs.docker.com/engine/swarm/secrets/)
- [Docker Configs](https://docs.docker.com/engine/swarm/configs/)
- [Docker Registry](https://docs.docker.com/registry/)
- [Docker Compose File](https://docs.docker.com/compose/compose-file/)
- [Docker Compose Override File](https://docs.docker.com/compose/extends/)
- [Docker Compose Environment File](https://docs.docker.com/compose/environment-variables/)

## Contributing

To contribute to this project, please fork the repository and create a pull request. Please make sure that all tests pass before creating a pull request.

console\.log\((.*)\)

[![fork with dotenv-vault](https://badge.dotenv.org/fork.svg?r=1)](https://vault.dotenv.org/project/vlt_565762ccdcc103449020c2b60ce0b63e09fde380341c9bd0381c25d111ce699c/example)
