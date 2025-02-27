### Prerequisite

* [Docker](https://docs.docker.com/desktop/)
---

### Installation Instructions
#### Get code

```
$ git clone git@github.com:cul-it/bcl-up_server_container.git
$ cd bcl-up_server_container
```

---
### Setup environment variables

* create a `.env` file by copying `.env.example` and renaming to `.env`
* edit `.env`
  * anything marked CHANGEME can be updated
  * change other environment variables if needed


---
### To Start the Server

Run app with Docker by executing these commands from the root directory of the app

```
$ docker-compose build
$ docker-compose up
```

#### To Stop the Server

```
$ docker-compose down
```
