**Note: This document is a work in progress (read, currently incomplete).**

Sequence Server can be deployed on Apache/Nginix with Phusion Passenger a.k.a mod_rails, or mod_rack.

## Setting up mod_rack

### Install `passenger` gem

    gem install passenger

### Install passenger module for Apache/Nginix module

    # for apache2
    passenger-install-apache2-module
    
    # for nginix
    passenger-install-nginix-module

Follow instructions on screen. The installer will let you know of any missing software that is required to setup passenger, and also how to install them.