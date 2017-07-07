Welcome to the crazyflie-osc wiki!

Here, you will find the OSC API documentation of the project.

### Client Module  
#### routes prefix : /client  

* `/add HOST PORT`
    * Asks the server to publish to a new OSC client.
    * `HOST` -> The IP address of the client.
    * `PORT` -> The port of the client.

* `/remove HOST PORT`
    * Removes an OSC client precedently added on the server.
    * `HOST` -> The IP address of the client.
    * `PORT` -> The port of the client.
---

### Crazyflie Module  
#### routes prefix : /crazyflie  

* `/{drone_id}/add RADIO_URI`
    * Connect to a drone through 2.4GHz radio.
    * `{drone_id}` -> The ID of the drone to create. (Used later to access it)
    * `RADIO_URI` -> the radio URI of the drone.

* `/{drone_id}/remove`
    * Disconnect and remove a drone.
    * `{drone_id}` -> The ID of the drone to delete.

* `/{drone_id}/goal X Y Z YAW`
    * Sends a 3D waypoint to a drone.
    * `{drone_id}` -> The ID of the drone to control.
    * `X` `Y` `Z` -> The position, in meter, to go to.
    * `YAW` -> The YAW rotation to achieve, in degrees.

* `/{drone_id}/goal/stop`
    * Stop sending goals to the drone.
    * `{drone_id}` -> The ID of the drone.

* `/{drones}/emergency`
    * Sends an emergency signal to one/multiple drones. Cuts the engines and need a full restart (disconnect/reconnect) before working again
    * `{drones}` -> MULTIPLE (see path_arg appendix). Drones IDs to send emergencies to.

* `/{drones}/lps/{nodes}/update_pos`  
    * Refreshes the LPS nodes positions for one/multiple given drone(s)
    * ##### Should not be useful
    * `{drones}` -> MULTIPLE (see path_arg appendix). Drones IDs to which we will refresh the LPS nodes positions.
    * `{nodes}` -> MULTIPLE (see path_arg appendix). Nodes IDs of which we refresh positions.

---

### Lps Module  
#### routes prefix : /lps  

* `/set_node_number NODE_NUMBER`
    * Set the number of LPS nodes in the current setup.
    * `NODE_NUMBER` -> The number of LPS nodes.

* `/{node_id}/set_position X Y Z`
    * Set the position of a LPS node.
    * `{node_id}` -> The ID of the LPS node of which we change the position. Starts at 0.
    * `X` `Y` `Z` -> The 3D position, in meters.

* `/{node_id}/reboot`  
    * Reboot a LPS node.
    * `{node_id}` -> The ID of the LPS node to reboot.

---

### Log Module  
#### routes prefix : /log  
* `/{drones}/add LOG_NAME`
* `/{drones}/{log_name}/add_variable VARIABLE_NAME VARIABLE_TYPE`
* `/{drones}/{log_name}/start`
* `/{drones}/send_toc`
* `/{drones}/send_toc/{toc variable}`

---

### Param Module  
#### routes prefix : /param  
* `/{drones}/{param_group}/{param_name}/set  VALUE`  
* `/{drones}/send_toc`  
* `/{drones}/send_toc/{toc_variable}`  
