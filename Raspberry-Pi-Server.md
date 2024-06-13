# Raspberry Pi Servers

## Components

### 1. Python Flask Server

The Flask server handles all incoming and outgoing information between the control agents and the mobile app. It listens on all interfaces on port 5000 and exposes the following APIs:

#### Public APIs

- **`/register`**: Creates a new user account.
  - **Method**: POST
  - **Parameters**:
    - `username`: Minimum 6 characters
    - `password`: Minimum 8 characters

- **`/login`**: Authenticates a user.
  - **Method**: POST
  - **Parameters**:
    - `username`
    - `password`

#### Authenticated APIs

All responses are in JSON format.

- **`/add_ca`**: Adds a new control agent.
  - **Method**: POST
  - **Parameters**:
    - `control_agent_ip`
    - `control_agent_port`
    - `control_agent_name` (optional)

- **`/remove_ca`**: Removes a control agent from the list. Only user-owned control agents can be removed.
  - **Method**: POST
  - **Parameters**:
    - `control_agent_ip`
    - `control_agent_port`

- **`/control_agents`**: Lists all control agents owned by the user along with the last 20 actions performed.
  - **Method**: GET

- **`/pool`**: Lists the most recent sensor data for each owned control agent.
  - **Method**: GET

- **`/action/<int:id>/<string:command>`**: Issues a command to a specific control agent. Only user-owned control agents can be commanded.
  - **Method**: GET
  - **Parameters**:
    - `id`: Control agent ID
    - `command`: Command to be executed

- **`/set_thresholds`**: Defines new thresholds for the sensors. Only supplied parameters are updated.
  - **Method**: POST
  - **Parameters** (optional):
    - `light_value_low`
    - `light_value_high`
    - `moisture_value_low`
    - `moisture_value_high`
    - `temperature_value_low`
    - `temperature_value_high`
    - `humidity_value_low`
    - `humidity_value_high`

- **`/thresholds/<int:id>`**: Retrieves current threshold values for a specific control agent.
  - **Method**: GET
  - **Parameters**:
    - `id`: Control agent ID

### 2. MQTT Mosquitto Server

The MQTT Mosquitto server is implemented to facilitate the publisher/subscriber model, enabling efficient communication between the Raspberry Pi and all control agents. This is a standard MQTT server setup with minimal customization. The server will be listening on the default port of 1883.

## Deployment

Deploying the servers is straightforward:

1. Navigate to the `src` folder where the `docker-compose.yml` file is located.
2. Run the following command to start the servers:

   ```bash
   docker-compose up
   ```
