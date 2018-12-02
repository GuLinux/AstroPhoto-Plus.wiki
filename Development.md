## Repository initialization
Clone the repository, then initialize all the git submodules using the following command:
```
git submodule init
git submodule update
```

## Development on docker
It's much easier to use docker and INDI simulators for regular development:

```
cd docker-compose/dev-server
docker-compose up
```

This will start backend and frontend dev servers, as well as other dependencies (redis, nginx).

### Development on real hardware

For actual hardware (camera, filter wheels) testing you need to run the application without docker.

You will need to install a webserver serving both backend and frontend endpoints.
There is an example configuration file in the `config/dev-webserver-conf` directory for nginx.

You will also need a redis instance, that must already be up and running before starting backend server.

### Start backend

```
cd backend
DEV_MODE=1 ./start-server --log-level debug
```

### Start frontend
```
cd frontend
yarn install
yarn start
```
