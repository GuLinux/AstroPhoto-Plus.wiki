# Installing StarQuew

At the moment you can choose between debian/ubuntu packages and generic tar archives.

You will find the available files under the [Releases](https://github.com/GuLinux/StarQuew/releases) github page for stable releases.

You can also download the latest build snapshots from the [development builds page](https://gulinux.net/downloads/StarQuew/). Higher numbers mean more recent build.

## Simple installation walkthrough

### Debian/Ubuntu packages.

This will be the artifact/file ending by `.deb`.

#### Prerequisites

Install INDI, either from your distribution packages, or (recommended) getting the latest INDI build from the [INDI website](http://indilib.org).

A web server (apache or nginx) is also required. If you don't have one already installed, the debian/ubuntu package will pull one for you (by default nginx).

Redis is also required for data storage.

#### Installation

Just double click the `.deb` file. You will be asked for a password to perform the installation.

Command line installation:
```
sudo apt install ./StarQuew-<version>.deb

#### Configuration

For the most part StarQuew will autoconfigure itself, or provide configuration parameters on the Settings page.

You will however need to define a user for the StarQuew backend service, and to configure the web server to serve the frontend app.

There is now a bash script that will setup everything automatically for you.

Open a terminal and run the following command:
```
StarQuew-ctl autosetup
```

Just follow the instructions on screen, and *StarQuew* will start automatically after setup finishes.

Run:
```
StarQuew-ctl logs
```

To check if the server started correctly.

Then open your browser to [http://localhost](http://localhost).

#### Upgrading

After downloading the new `.deb` file, run the following commands:
```
./sudo apt install ./StarQuew-<new-version>.deb
sudo StarQuew-ctl restart

### Arch Linux

There is now an AUR build here: [https://aur.archlinux.org/packages/starquew/](https://aur.archlinux.org/packages/starquew/).

After installing the package, follow the instructions below in *Other distributions*, skipping to the *Configuration* subsection.

### Other distributions

#### Install files
Grab the `.tar.gz` archive present in the releases/development builds pages.

Unpack the archive to your system directory using the following command:

```
sudo tar xf StarQuew-<version>.tar.gz -C /usr --strip-components=1
```

#### Configuration

Firstly, you need to configure the backend server:
```
sudo StarQuew-ctl setup-backend $USER
sudo StarQuew-ctl start-redis
sudo StarQuew-ctl autostart
```

Watch for proper boot using `StarQuew-ctl logs`, and then open your browser to [http://localhost:5000](http://localhost:5000).

You should also install a web server (nginx is highly recommended). Sample configuration files can be found here: [https://github.com/GuLinux/StarQuew/tree/master/config/prod-webserver-conf](https://github.com/GuLinux/StarQuew/tree/master/config/prod-webserver-conf). You should refer to your webserver distribution docs on how to include these files, as this changes depending on packaging choices.


### Development

Firstly initialize all the git submodules using the following command:
```
git submodule init
git submodule update
```

#### Development on docker
It's much easier to use docker and INDI simulators for regular development:

```
cd docker-compose/dev-server
docker-compose up
```

This will start backend and frontend dev servers, as well as other dependencies (redis, nginx).

#### Development on real hardware

For actual hardware (camera, filter wheels) testing you need to run the application without docker.

You will need to install a webserver serving both backend and frontend endpoints.
There is an example configuration file in the `config/dev-webserver-conf` directory for nginx.

You will also need a redis instance, that must already be up and running before starting backend server.

##### Start backend

```
cd backend
DEV_MODE=1 ./start-server --log-level debug

##### Start frontend
```
cd frontend
npm install
npm start
```
