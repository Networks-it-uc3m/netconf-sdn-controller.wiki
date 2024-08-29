# Clone Repository
First, clone the repository where the CCIPS application and configurations are stored. Use the following command:
```bash
git clone https://github.com/Networks-it-uc3m/netconf-sdn-controller.git
```
# Initial Setup Steps
Before proceeding with the configuration and deployment of IPsec tunnels, ensure that the necessary .oar file for the ONOS application is available. This file is required to run the CCIPS application on ONOS. If modifications have been made to the source code, or if the .oar file is not present in the build/Onos directory, follow these steps:

1. Navigate to the **/ccips-app** directory where the source code for the CCIPS application is located.

2. Run the following Maven command to clean and build the project. This will compile the source code and package it into the .oar file.
```bash
mvn clean install
```
3. After the build is complete, a **/target** directory will be created within the ccips-app directory. The file ccips-app-1.0-SNAPSHOT.oar will be located in this directory.
4. Copy the ccips-app-1.0-SNAPSHOT.oar file from the **/target** directory to the **/build/Onos** directory. This is where the Docker image for ONOS will pick it up for internal installation.
```bash
rm -f build/Onos/ccips-app-1.0-SNAPSHOT.oar
cp target/ccips-app-1.0-SNAPSHOT.oar build/Onos/
```

# Build docker images
Before deploying the different network scenarios, it’s essential to build the required Docker images. This includes the ONOS image and the standalone agent image based on the Netopeer2 platform.
### Onos
To build the ONOS Docker image, navigate to the [build/Onos](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/build/Onos) directory and run:
```bash
docker build -t onos_ccips:latest .
```
> [!NOTE]
> The ONOS image used is based on version 2.7-latest. The Dockerfile is designed to include the .oar file for the CCIPS application, while also setting an entrypoint that runs a script when the container is started. This script ensures that all necessary Netconf bundles are loaded, and the CCIPS application is installed and activated within ONOS automatically.
### Agent
To build the standalone agent image, navigate to the [build/Agent](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/build/Agent) directory and run:
```bash
docker build -t agent:latest .
```
> [!NOTE]
>The Netopeer2 Netconf server, on which the agent is based, was initially incompatible with ONOS due to the use of different authentication algorithms during the SSH session establishment, which is required for Netconf communications. To resolve this issue, the version of the ssh-core library used by Netopeer2 had to be modified. This new version was uploaded to Docker Hub, and the agent's Dockerfile was updated to use the modified Netopeer2 image from Docker Hub to ensure compatibility with ONOS.
# Deploy
Once the Docker images are successfully built, you can move on to deploying the different network scenarios. Each scenario (H2H and G2G) represents different network configurations and use cases. The deployment is managed using docker-compose, which launches both the ONOS controller and the agents. Each component (ONOS and the agents) uses its own separate Docker image, ensuring that they are configured and run independently but are still able to communicate within the defined network.

> [!IMPORTANT]
> When the ONOS Docker container is launched, the necessary Netconf bundles will be automatically activated within ONOS. Additionally, the CCIPS application will be installed and activated, enabling ONOS to manage the devices and set up IPsec tunnels based on the configuration provided.



## Deploy H2H (Host-to-host) scenario
The Host-to-Host (H2H) scenario involves two host devices communicating directly with each other via ONOS and the Netopeer2 agents. The necessary Docker networks and exposed ports will be automatically configured during this deployment process.
To deploy the H2H scenario, first navigate to the [netconf-scenarios/h2h](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/netconf-scenarios/h2h) directory. This directory contains the docker-compose.yml file that defines the H2H network and how the containers should be orchestrated. Once inside the directory, execute the following command to launch the scenario:
```bash
docker-compose up
```
![](https://github.com/Networks-it-uc3m/netconf-sdn-controller/blob/0d32413929ecf8314ce3d219f8ab964157e064e2/dockercompose_h2h.png)
## Deploy G2G (Gateway-to-Gateway)
The Gateway-to-Gateway (G2G) scenario is designed to simulate communication between two gateways. Like the H2H scenario, the deployment process involves setting up Docker containers, configuring networks, and exposing the required ports for communication. To deploy the G2G scenario, navigate to the [netconf-scenarios/g2g](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/netconf-scenarios/g2g) directory. This directory contains the docker-compose.yml file specific to the G2G scenario.

To launch the G2G scenario, execute the following command:
```bash
docker-compose up
```
![](https://github.com/Networks-it-uc3m/netconf-sdn-controller/blob/0d32413929ecf8314ce3d219f8ab964157e064e2/dockercompose_g2g.png)
# Add Netconf Devices (Agents)
Once the network scenarios (H2H or G2G) are deployed, the next step is to configure the Netconf devices (agents) so that the ONOS controller can manage them. This requires providing ONOS with information about how to connect to each device, including details like IP address, port, username, and password. Additionally, you need to specify which driver ONOS should use to interact with the device.

> [!WARNING]
>Each scenario (H2H or G2G) has its own netconf-cfg.json configuration file, located within the respective scenario folder. Make sure to use the correct configuration file depending on the scenario you are deploying.

Once you are in the appropriate folder, you can send the Netconf configuration to ONOS by running the following curl command:
```bash
curl -X POST -H "content-type:application/json" \
http://localhost:8181/onos/v1/network/configuration \
-d @netconf-cfg.json --user onos:rocks
```
Here is an example of a netconf-cfg.json file that illustrates how to define a Netconf device for ONOS:
```json
{
  "devices": {
    "netconf:<ip>:<port>": {
      "netconf": {
        "ip": "<ip>",
        "port": <port>,
        "username": "<username>",
        "password": "<password>"
      },
      "basic": {
        "driver": "<driver-name>"
      }
    }
  }
}
```
# Traffic Monitoring
Before establishing the IPsec tunnels, it's important to monitor traffic between the routers to ensure that network communications are functioning correctly and to validate the behavior once the tunnels are established.
### H2H
1. Monitor Traffic on Router A
```bash
docker exec -it router-a tcpdump
```
2. Initiate Traffic on Router B
```bash
docker exec -it router-b ping 172.20.0.2
```
### G2G
1. Configure Routing and Monitor Traffic on Router A
```bash
docker exec -it router-a bash
ip route add 192.168.1.0/24 via 172.20.0.3
tcpdump
```
2. Configure Routing and Monitor Traffic on Router B
```bash
docker exec -it router-b bash
ip route add 192.168.0.0/24 via 172.20.0.2
tcpdump
```

3. Initiate Traffic from Client Domain A
```bash
docker exec -it client-domainA sh
ping 192.168.1.100
```

# Managing IPsec Tunnels
## Create IPsec tunnel
The next step is to establish an IPsec tunnel to secure communication between agents
### H2H
For the H2H scenario, an IPsec tunnel is created between two hosts. The HTTP POST request specifies both the control and data IP addresses. The control IP addresses are used for communication between ONOS and the agents, while the data IP addresses are the ones used for traffic between the hosts. Additionally, the request includes the encryption algorithm, integrity checks, and the soft and hard limits for data, packets, and time. Submit the following HTTP POST request to create the tunnel:
```bash
curl -X POST http://localhost:8181/onos/ccips \
-H "Content-Type: application/json" \
-d '{
  "ipData1": "172.20.0.2",
  "ipControl1": "172.20.0.2",
  "ipData2": "172.20.0.3",
  "ipControl2": "172.20.0.3",
  "encAlg": "des-cbc",
  "intalg": "md5",
  "nBytesSoft": "1000000",
  "nPacketsSoft": "10000",
  "nTimeSoft": "30",
  "nTimeIdleSoft": "100000",
  "nBytesHard": "20000000000",
  "nPacketsHard": "200000000",
  "nTimeHard": "3000000",
  "nTimeIdleHard": "12000"
}' -w "\n%{http_code}\n" --user onos:rocks
```

### G2G
For the G2G scenario, the IPsec tunnel is created between two gateways. In this case, the request not only includes control and data IP addresses, but also the subnets between which the tunnel will be established.
Submit the following HTTP POST request to establish the tunnel:
```bash
curl --location 'http://localhost:8181/onos/ccipstest-app/sample/edit-netconf' -H "Content-Type: application/json" -d '{ "networkInternal1": "192.168.0.0/24","ipData1": "172.20.0.2", "ipControl1": "172.20.0.2","networkInternal2": "192.168.1.0/24", "ipData2": "172.20.0.3", "ipControl2": "172.20.0.3", "encAlg": "des-cbc", "intalg": "md5", "nBytesSoft": "0", "nPacketsSoft": "1000000", "nTimeSoft": "80", "nTimeIdleSoft": "10000", "nBytesHard": "100000", "nPacketsHard": "100000", "nTimeHard": "3000000", "nTimeIdleHard": "100000"}' --user onos:rocks

```

## Check ipsec tunnel configuration
 To check the status of an individual IPsec SA, use the following HTTP GET request by replacing {reqId} with the request ID of the specific tunnel:
```bash
curl -X GET http://localhost:8181/onos/ccips/{reqId} -w "\n%{http_code}\n" --user onos:rocks
```

## Delete Ipsec SA
To remove or delete an existing IPsec Security Association, use the following HTTP DELETE request by providing the relevant {reqId}:
```bash
curl -X DELETE http://localhost:8181/onos/ccips/{reqId} -w "\n%{http_code}\n" --user onos:rocks
```

## Check stored configurations
If you need to review all existing configurations stored in ONOS for IPsec tunnels and devices, you can retrieve them using the following HTTP GET request:
```bash
curl -X GET http://localhost:8181/onos/ccips -w "\n%{http_code}\n" --user onos:rocks
```

# Managing Certificates
Certificates play a key role in ensuring the security of communications between ONOS and the agents. Currently, the functionality to store certificates in ONOS is fully implemented, allowing you to manage and retrieve certificates via the REST API. However, the feature to use these certificates for encrypting keys and implementing the ENARX version of the agents is not yet available.

## Upload new certificate
To upload a new certificate to ONOS, use the following HTTP POST request. Replace {Certificate_file} with the path to your certificate file:
```bash
curl -X POST http://localhost:8181/onos/ccips/certificate -H "content-type:application/json" -d @{Certificate_file} -w "\n%{http_code}\n" --user onos:rocks
```

## Check Certificate
To check the details of a specific certificate by its UUID, send an HTTP GET request:
```bash
curl -X GET http://localhost:8181/onos/ccips/certificate/{Certificate_UUID} -w "\n%{http_code}\n" --user onos:rocks
```

## Check All Certificates
To view a list of all certificates stored in ONOS, use the following command:
```bash
curl -X GET http://localhost:8181/onos/ccips/certificate -w "\n%{http_code}\n" --user onos:rocks
```
