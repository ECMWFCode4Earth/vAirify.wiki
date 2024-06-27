This page details the architecture of the system and gives an overview of how the various parts of the solution fits together.

# Context Overview

To give context, the vAirify application's main requirement is to highlight variations between the forecast and in-situ data for various pollutants. To this end it retrieves data from CAMs (the forecast) and OpenAQ (the in-situ data). The vAirify application also includes a web front end to allow ECMWF users to view the differences.

<p align="center">
  <img src="https://github.com/ECMWFCode4Earth/vAirify/assets/53617747/c8a59b16-b880-44b6-8716-e9c7a0f33785" alt="Context Diagram drawio"/>
</p>

# Application Level Overview

Zooming in on the vAirify application slightly we can see the solution is made up of 4 applications, and 2 data stores. 

<p align="center">
  <img src="https://github.com/ECMWFCode4Earth/vAirify/assets/53617747/263e39b2-f707-4fd3-ad84-2105a84ce57e" alt="Container Diagram drawio"/>
</p>

NB : All diagrams created using [Draw.io](https://www.drawio.com/about)
