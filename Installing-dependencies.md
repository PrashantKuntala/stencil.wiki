## cookiecutter

- Requires cookiecutter >= 1.7.2
- Install it from [here](https://cookiecutter.readthedocs.io/en/1.7.2/installation.html)

## NodeJS

- Requires nodejs >= 10 (or any latest release)
- Install from [here](https://nodejs.org/en/download/)

## MongoDB

- Requires mongoDB >= 4.0.1
- Install mongoDB for MacOS using tarball from [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x-tarball/)

**Installing MongoDB using [homebrew](https://brew.sh/)**

- Add mongoDB Homebrew Tap

```
brew tap mongodb/brew
```

- Install mongodb community server

```
brew install mongodb-community@4.2
```

- Before you start MongoDB for the first time, create the directory to which the `mongod` process will write data. I'm creating a folder on my `~/Desktop` for simplicity.

```
mkdir -p ~/Desktop/mongo-data/db
```

- To start your mongodb server

```
mongod --dbpath ~/Desktop/mongo-data/db
```

- Open an another terminal tab, you can access the mongo prompt using the below command

```
mongo
```

## Docker (optional)

> Only if you plan to dockerize your final applications

- Requires Docker >= 19.03
- Install from [here](https://docs.docker.com/get-docker/)

