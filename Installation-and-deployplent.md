## Installation and deployplent

# Build docker images
Before deploying the different network scenarios, it’s essential to build the required Docker images. This includes the ONOS image and the standalone agent images based on the Netopeer2 platform.
### Onos
To build the ONOS Docker image, navigate to the [build/Onos](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/build/Onos) directory and run:
```bash
docker build -t onos_ccips:latest .
```

### Agent
To build the standalone agent image, navigate to the [build/Agent](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/build/Agent) directory and run:
```bash
docker build -t agent:latest .
```
> [!NOTE]
> Useful information that users should know, even when skimming content.
# Deploy
Once the Docker images are successfully built, you can move on to deploying the different network scenarios. Each scenario (H2H and G2G) represents different network configurations and use cases.
## Deploy H2H (Host-to-host) scenario
The Host-to-Host (H2H) scenario involves two host devices communicating directly with each other via ONOS and the Netopeer2 agents. The necessary Docker networks and exposed ports will be automatically configured during this deployment process.
To deploy the H2H scenario, first navigate to the [netconf-scenarios/h2h](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/netconf-scenarios/h2h) directory. This directory contains the docker-compose.yml file that defines the H2H network and how the containers should be orchestrated. Once inside the directory, execute the following command to launch the scenario:
```bash
docker-compose up
```
## Deploy G2G (Gateway-to-Gateway)
The Gateway-to-Gateway (G2G) scenario is designed to simulate communication between two gateways. Like the H2H scenario, the deployment process involves setting up Docker containers, configuring networks, and exposing the required ports for communication. To deploy the G2G scenario, navigate to the [netconf-scenarios/g2g](https://github.com/Networks-it-uc3m/netconf-sdn-controller/tree/4a477ea4fb024a4ef79ed42aaa6d8f9499adba8f/netconf-scenarios/g2g) directory. This directory contains the docker-compose.yml file specific to the G2G scenario.

To launch the G2G scenario, execute the following command:
```bash
docker-compose up
```

# Add Netconf Devices (Agents)
Once the network scenarios (H2H or G2G) are deployed, the next step is to configure the Netconf devices (agents) so that the ONOS controller can manage them. This requires providing ONOS with information about how to connect to each device, including details like IP address, port, username, and password. Additionally, you need to specify which driver ONOS should use to interact with the device.

Each scenario (H2H or G2G) has its own netconf-cfg.json configuration file, located within the respective scenario folder. Make sure to use the correct configuration file depending on the scenario you are deploying:
* For H2H: Navigate to the netconf-scenarios/h2h folder.
* For G2G: Navigate to the netconf-scenarios/g2g folder.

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
### Create tunnel H2H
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

### Create tunnel G2G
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

### Check ipsec SA configuration
```bash
curl -X GET http://localhost:8181/onos/ccips/{reqId} -w "\n%{http_code}\n" --user onos:rocks
```

### Delete Ipsec SA
```bash
curl -X DELETE http://localhost:8181/onos/ccips/{reqId} -w "\n%{http_code}\n" --user onos:rocks
```

### Check stored configurations
```bash
curl -X GET http://localhost:8181/onos/ccips -w "\n%{http_code}\n" --user onos:rocks
```

```

## Certificates

### Upload new certificate
```bash
curl -X POST http://localhost:8181/onos/ccips/certificate -H "content-type:application/json" -d @{Certificate_file} -w "\n%{http_code}\n" --user onos:rocks
```

### Check Certificate
```bash
curl -X GET http://localhost:8181/onos/ccips/certificate/{Certificate_UUID} -w "\n%{http_code}\n" --user onos:rocks
```

### Check All Certificates
```bash
curl -X GET http://localhost:8181/onos/ccips/certificate -w "\n%{http_code}\n" --user onos:rocks
```





# Tunnel Test

### Test connectivity between agents
```bash
docker exec -it agentspirs1 bash
```
```bash
apt install iputils-ping
```
```bash
ping [ip_agentspirs2]
```


### Capture packets with tcpdump
```bash
docker exec -it agentspirs2 bash
```
```bash
apt install tcpdump
```
