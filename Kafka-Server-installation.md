This section covers the steps how to run the server in Docker swarm.
# Steps:
1. Download the setup.sh script in a prefered directory `wget https://raw.githubusercontent.com/enchobelezirev/iot/master/setup.sh`
2. Make script executable: `chmod +x <path-to-downloaded-setup.sh>`
3. Execute the script: `./setup.sh [DIR]`
   *  [DIR] is optional argument that tells where the repository to be cloned on the local system. If not specified, the default value is ${HOME} environment variable

# Combined step:
Go to your prefered directory and execute:
`wget https://raw.githubusercontent.com/enchobelezirev/iot/master/setup.sh && chmod +x setup.sh && ./setup.sh [DIR]`


# Description:
The setup script will download the repository in which the server is located and will run it as a Docker images. This setup requires Docker and Docker Compose to be installed and Docker to be running.
If the script is ran twice after the installation - each sequential run will try to update the kafka docker swarm and try to re-setup the server.
Observation of the kafka-connect could be done in order to get more good understanding what is happening. For that the following command could be used:
```docker logs kafka-connect -f```