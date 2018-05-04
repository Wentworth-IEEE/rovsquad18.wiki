# Overview
This is a service found in `/etc/systemd/system/`. It runs the `/opt/cameras/startMobius.sh` script, runs on startup thanks to `systemd`. This creates a network stream that displays the Mobius's camera feed on :8081/?action=stream.
