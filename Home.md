The farm operation platform is a collection of projects.

| Project        | Full Name                 | Description                                                  |
| :------------- | :----------------------- | :------------------------------------------------------------ |
| [fop](https://github.com/ferguman/fop) | farm operation platform | Documentation for fop related projects |
| [fopd](https://github.com/ferguman/fopd) | fop device <br> | Device controller that can control hardware, read sensors, communicate via MQTT, communicate via the fop cloud API. Includes OTA update client and local web site for configuration and control. |
| [fopms](https://github.com/ferguman/fopms) | fop management server | fop admin portal |
| [fopmti](https://github.com/ferguman/fopmti) | fop message topic interpretter | fop compatible MQTT broker |
| [fopwc](https://github.com/ferguman/fopwc) | fop web client | fop user vue based web client |
| [fopws](https://github.com/ferguman/fopws) | fop web services | Exposes the fop cloud APIs |
| [Mender post-processor](https://github.com/ferguman/fopd_mender_post_process) | | Post-process Mender image and artifact files to ensure fopd compatibility.|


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
