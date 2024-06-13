# Raspberry Pi

## Structure

### Python Server

To deal/process all the information received/sent to both the Control Agents (arduinos) and mobile app we deployed a Flask Python Server. This server will be listening on all interfaces on port 5000.

The server exposes the following APIs:


`/register` -> Used to create a new account. POST request which includes `username` (min. 6 chars) and `password` (min. 8 chars).

`/login` -> Used to authenticate the user. POST request expecting `username` and `password`

================= REQUIRES AUTHENTICATION =====================================

**All information is returned in json format**

`/add_ca` -> Used to add a new Control agent to the server. It's a POST request requiring `control_agent_ip`, `control_agent_port` and an optional `control_agent_name`.

`/remove_ca` -> Used to remove a Control Agent from our list. POST request expecting `control_agent_ip` and `control_agent_port`. Can only removed own Control Agents

`/control_agents` -> Used to list all currently owned control agents. GET request which will not only list the user owned control agents but also the last 20 actions performed on the control agent (actuator actions triggered both by the user and the control agent itself)

`/pool` -> Used to list the most recent pools made for each owned control agent. GET request which retrieves the most recent values (from the sensors) gathered from each of the control agents.

`/action/<int:id>/<string:command>` -> Used to issue an action from the user. GET request which tell control agent {id} to perform the {command} command. Can only be used with owned control agents.

`/set_thresholds` -> Used to define new thresholds for the sensors. POST request with flexibility in which parameters are passed. At max, it can receive, 

`light_value_low`, `light_value_high`, `moisture_value_low`, ... (applied to `light`, `moisture`, `temperature` and `humidity`). Parameters which are not supplied remain the same as the previous one.

`/thresholds/<int:id>` -> Used to retrieve current values for the thresholds. GET request which returns all thresholds values for the supplied control agent, if owned.

### MQTT server

We deployed the MQTT mosquitto server to serve as the publisher/subscriber implementation of the system in order for the raspberry pi to communicate with all control agents. This is a standard implementation of the MQTT server with not many changes.

## Deployment

In order to deploy both server the only step needed is to move into the src folder (where the docker-compose.yml is located) and execute `docker-compose up` or `docker-compose up -d` to run it in the background.
