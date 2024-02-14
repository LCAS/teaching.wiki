<!--
  ## VNC server setup (needed once)
  Find out from a member of staff if your robot is not yet configured for the remote connection. If it is not then perform the following steps:

  * Search for the Startup Applications tool and add the vino VNC (Virtual Network Computing) server to the start-up programmes: `Name: vino`, `Command: /usr/lib/vino/vino-server`, `Comment: start VNC server`. Save and close.

  * Set the following options in a terminal window:
    ```
    gsettings set org.gnome.Vino prompt-enabled false
    gsettings set org.gnome.Vino authentication-methods '[]'
    gsettings set org.gnome.Vino require-encryption false
    ``` 

  * Reboot the robot by issuing the `reboot` command in the terminal.
-->
## Remote SSH connection
  * Connect to the robot using SSH. In VSC, first, connect to the robot by SSH (install `Remote - SSH` in the Extensions tab if required):
    * Show All Commands (`Ctrl` + `Shift` + `P`) and then start typing `Remote-SSH: Connect to Host…`.  
    * `Add New SSH Host..` `ssh agilex@limo_IP` and `Select SSH configuration file to update:` select `.ssh/config`.
    * Press `Connect` in the `Host added!` window.
    * Specify remote platform: `Linux` and enter password: `agx`.

  You should be now remotely connected to the robot.

## Robot bring up

When connected via ssh to the robot, do the following steps:

1. (only required once: install docker compose: `curl https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/install-docker-compose.sh | bash -`
1. download the docker-compose file from https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/docker-compose.yaml to the home directory on the robot using this command: `curl -o ~/docker-compose.yaml https://raw.githubusercontent.com/LCAS/limo_ros2/humble/.devcontainer/on_limo/docker-compose.yaml`
1. login to the docker registry: `docker login -u lcas -p lincoln lcas.lincoln.ac.uk`
1. run `docker compose up` (note this will take a very long time when done for the first time, as the new image is pulled from the server)
