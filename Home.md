The farm operation platform is a collection of projects.

| Project        | Full Name                 | Description                                                  |
| :------------- | :----------------------- | :------------------------------------------------------------ |
| [fop](https://github.com/ferguman/fop) | Farm Operation Platform | Documentation for fop related projects |
| [fopd](https://github.com/ferguman/fopd) | fop Device <br> | Device controller that can control hardware, read sensors, communicate via MQTT, communicate via the fop cloud API. Includes OTA update client and local web site for configuration and control. |
| [Mender post-processor](https://github.com/ferguman/fopd_mender_post_process) | | Post process Mender image and artifact files to make them compatible fop devices.|

fopdw - cloud based control and monitoring dashboard

mti - MQTT broker for fop communications

fws - fop web service - supports API for fop communications. fws is a minsnomer because this site also hosts admin consoles.

fws exposes the following interfaces:
1) admin - The standard Django admin interface for fop db tables
2) fop - Centralized management console for all fop services
3) fop_api - REST API for fop clients
2) image_upload - An image upload/download service for fop clients
3) graphql - A GraphQL API for the fop database

fopvue - vue.js based client for fop control and monitoring

fopd - fop device sofware for local raspberry pi based controllers

openag-firmware - micro-controller code that supports configuration of custom sensors and actuators.  Currently runs on Arduino Mega 2560.
