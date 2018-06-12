# Installing StarQuew

At the moment you can choose between debian/ubuntu packages and generic tar archives.

You will find the available files under the [Releases](https://github.com/GuLinux/StarQuew/releases) github page for stable releases (none yet!).

You can also download the latest build snapshots from the [development builds page](https://gulinux.net/downloads/StarQuew/). Higher numbers mean more recent build.

## Simple installation walkthrough

### Debian/Ubuntu packages.

This will be the artifact/file ending by `.deb`.

#### Prerequisites

Install INDI, either from your distribution packages, or (recommended) getting the latest INDI build from the [INDI website](http://indilib.org).

#### Installation

Just double click the `.deb` file. You will be asked for a password to perform the installation.

#### Configuration

For the most part StarQuew will autoconfigure itself, or provide configuration parameters on the Settings page.

You will however need to define a user for the StarQuew backend service.

For your convenience, it is recommended to use the current user.


To configure the StarQuew main user, simply open a shell and run the following commands:

```
whoami # Returns the current username, in this example "marco"

sudo systemctl edit StarQuew
```
This will open a text editor, usually `vim` or `nano`.

Then, type the following into the editor:
```
[Service]
User=marco
```

Save and exit: `:wq` with `vim`, `CTRL+X` with `nano`.

Now enable and start the `StarQuew` web service:
```
sudo systemctl enable StarQuew
sudo systemctl start StarQuew
```

StarQuew should now be accessible from your web browser at [http://localhost](http://localhost)


