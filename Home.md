Welcome to the crazyflie-osc wiki!

Here, you will find the OSC API documentation of the project.

### Client Module  
#### routes prefix : /client  
* `/add`  
* `/remove`  

---

### Crazyflie Module  
#### routes prefix : /crazyflie  
* `/{drone_id}/add`  
* `/{drone_id}/remove`  
* `/{drone_id}/goal`  
* `/{drone_id}/goal/stop`  
* `/{drones}/emergency`  
* `/{drones}/lps/{nodes}/update_pos`  

---

### Lps Module  
#### routes prefix : /lps  
* `/set_node_number`  
* `/{node_id}/set_position`  
* `/{node_id}/reboot`  

---

### Log Module  
#### routes prefix : /log  
* `/{drones}/add`
* `/{drones}/{log_name}/add_variable`
* `/{drones}/{log_name}/start`
* `/{drones}/send_toc`
* `/{drones}/send_toc/{toc variable}`

---

### Param Module  
#### routes prefix : /param  
* `/{drones}/{param_group}/{param_name}/set`  
* `/{drones}/send_toc`  
* `/{drones}/send_toc/{toc_variable}`  
