This repository contains a Plant Management Application developed using React Native. The application allows users to manage their plants, set thresholds for plant conditions, and view logs of actions performed on each plant. Additionally, users can register and log in to the application to access their dashboard.

# Features

* User Authentication: Register and log in to manage your plants.
* Plant Management: Add, remove, and view plants.
* Set Thresholds: Configure thresholds for plant conditions such as water, heat, light, and humidity.
* View Logs: See logs of actions performed on each plant.
* Pool Data: View current values of various conditions for each plant.

# Dashboard
The Dashboard component is the main screen where users can manage their plants. It allows users to:

* Add a new plant.
* Remove an existing plant.
* Send commands to water, heat, or light a plant.
* Set thresholds for plant conditions.
* View logs of actions performed on each plant.
* View current condition values for each plant.

# AuthScreen

The AuthScreen component handles user registration and login. Users can switch between registering a new account and logging in to an existing account.

# Usage
Register/Login:

Use the AuthScreen component to register a new user or log in with existing credentials.
Dashboard:

After logging in, navigate to the Dashboard component to manage your plants.
Add a new plant by clicking the "Add Plant" button.
Set thresholds for plant conditions, send commands to water, heat, or light the plant, and view logs of actions.
View Pool Data:

Click the "I" button on a plant card to view the current values of various conditions for the plant.