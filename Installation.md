# Installing StarQuew

At the moment you can choose between debian/ubuntu packages and generic tar archives.

You will find the available files under the [Releases](https://github.com/GuLinux/StarQuew/releases) github page for stable releases (none yet!).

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

### Other distributions

Grab the `.tar.gz` archive present in the releases/development builds pages.

Unpack the archive to your system directory using the following command:

```
sudo tar xf StarQuew-<version>.tar.gz -C /usr --strip-components=1
```

You can now follow the steps as described in the **Configuration** secton of the **Debian/Ubuntu** section

