<p align="center">
	<img src="https://raw.githubusercontent.com/vmstan/gravity-sync/master/docs/gravity-header.svg" width="80%" alt="Gravity Sync">
</p>

What is better than a [Pi-hole](https://github.com/pi-hole/pi-hole) blocking ads via DNS on your network? That's right, two Pi-hole blocking ads on your network!

But if you have more than one Pi-hole in your network you'll want a simple way to keep the list configurations and local DNS settings identical between the two. That's Gravity Sync.

## Features

Gravity Sync will:

- Sync the Adlist database (allow/block list) configurations stored in `gravity.db` between multiple Pi-hole.
- Sync the Local DNS Settings stored in `custom.list` between multiple Pi-hole.
- Provide an easy way to keep this happening in the background.

Ideally you set up Gravity Sync and forget about it -- and in the long term, it would be awesome if the Pi-hole team made this entire script unnecessary.

### Limitations

Gravity Sync will **not**:

- Overwrite individual Pi-hole specific settings such as the device's network configuration, admin/API passwords/keys, upstream DNS resolvers, etc.
- Keep DHCP settings or device leases synchronized.

### Disclaimer

Gravity Sync is not developed by or affiliated with the Pi-hole project. This is an effort that seeks to implement replication, which is currently not a part of the core Pi-hole product. The code has been tested across multiple user environments but there always is an element of risk involved with running any arbitrary software you find on the Internet.

## Setup Steps

1. [Read the installation Requirements!](https://github.com/vmstan/gravity-sync/wiki/System-Requirements)
2. [Prepare your Pi-hole hosts.](https://github.com/vmstan/gravity-sync/wiki/Installing#primary-pi-hole)
3. [Install Gravity Sync to your secondary Pi-hole.](https://github.com/vmstan/gravity-sync/wiki/Installing#secondary-pi-hole)
4. [Configure your Gravity Sync installation.](https://github.com/vmstan/gravity-sync/wiki/Installing#configuration)
5. [Test your Gravity Sync install.](https://github.com/vmstan/gravity-sync/wiki/Installing#execution)
6. [Automate future synchronizations.](https://github.com/vmstan/gravity-sync/wiki/Installing#automation)
7. [Profit.](https://memory-alpha.fandom.com/wiki/Rules_of_Acquisition)