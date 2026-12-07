# Ranger Control

A phone control page for the mBot Ranger running the RangerGeofence sketch.
It talks to the Makeblock Bluetooth module with Web Bluetooth.

Live page: https://arkie76.github.io/ranger-control/

On iPhone, open the link in the free **Bluefy** browser (Safari has no Web Bluetooth),
tap **Connect**, and pick the Makeblock device. On Android or a computer, Chrome or Edge works.
If the Ranger doesn't appear in the list, open the link with `#all` on the end.

Commands sent: g=AUTO, r=RTL, h=HOLD, w/a/s/d=drive (held), x=stop, z=reset origin, c=raw values.
