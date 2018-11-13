# Running FlexRAN for a single eNB (USRP B210) and a COTS UE

In this tutorial we present a simple FlexRAN setup where the FlexRAN controller is connected  to a single OAI eNodeB and FlexRAN agent with a single COTS UE attached. This tutorial assumes that you are already familiar with deploying and configuring an OAI testbed using openair-cn for the EPC part and therefore only the parts that are different from the regular proess will be presented here. For more information on how to deploy a basic OAI + openair-cn testbed, please read the tutorial provided in: https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew

The deployment discussed in this tutorial uses different physical machines for the deployment of the controller, the eNB+agent and the EPC components.

## Building and running the FlexRAN controller

First download the source code of the controller and build it along with its dependencies.

```shell
$ git clone https://github.com/fon/flexran-sdran.git
$ cd ./flexran-sdran
$ git submodule init
$ git submodule update --remote flexran-rtc
$ cd ./flexran-rtc
$ ./tools/install_dependencies # This will install all the required dependencies for the controller
$ ./build_flexran_rtc.sh # Build the controller
```
Then run the controller to expect for incoming agent connections and REST calls. The controller is configured by default to listen on TCP port 2210 for incoming agent connections and on TCP port 9999 for REST API calls.

```shell
$ ./run_flexran_rtc.sh
```

## Building and running the openair-cn EPC

Building, configuring and running openair-cn is identical to a regular OAI deployment. Detailed instructions on how to do this can be found in https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/HowToConnectCOTSUEwithOAIeNBNew for the case of EPC+HSS on a different host than the eNB.

## Building and running the OAI eNB and the FlexRAN agent

Download the source code of the agent. The FlexRAN agent currently uses a branch of OAI called _feature-68-enb-agent_. This branch is kept in sync with the develop branch of OAI, so all the new OAI features can be found there. 

```shell
$ git clone https://github.com/fon/flexran-sdran.git
$ cd ./flexran-sdran
$ git submodule init
$ git submodule update --remote flexran-agent
$ cd ./flexran-agent
```
Create an agent cache to store the Virtual Subsystem Functions (VSFs) of FlexRAN. Omitting this step can lead to agent crashes. 

```shell
$ ./cmake_targets/tools/make_agent_cache
```
Build the OAI eNB +  FlexRAN agent dependencies. The build process is identical to that of OAI with the addition of a "-a" flag in the build parameters to enable agent compilation.

```shell
$ source oaienv
$ cd cmake_targets
$ ./build_oai -I --eNB -x --install-system-files -w USRP  --install-optional-packages  -a
```
### Configuring the FlexRAN agent

Configuration of the eNB should be done in the same as that of a regular OAI deployment apart from a section dedicated to the communication of the FlexRAN agent with the FlexRAN controller. A template configuration file can be found in (`$AGENT_DIR/targets/PROJECTS/GENERIC-LTE-EPC/CONF/enb.band7.flexran.usrpb210.conf`).

```
NETWORK_CONTROLLER :
    {
        FLEXRAN_AGENT_INTERFACE_NAME = "eth1";    # Interface used for the communication of the controller with the agent
        FLEXRAN_AGENT_IPV4_ADDRESS = "10.0.2.5/30";    # IP of the FlexRAN controller
        FLEXRAN_AGENT_PORT = 2210;    # Port the FlexRAN controller is listening to for incoming connections. 
        FLEXRAN_AGENT_CACHE = "/mnt/oai_agent_cache";    # This should be left to the default value
    };
```

### Compiling and running the FlexRAN agent

Before running the OAI eNB + FlexRAN agent make sure that the FlexRAN controller and the EPC + HSS are already running and waiting for incoming connections.

```shell
./cmake_targets/build_oai -w USRP -x -c --eNB -a
cd cmake_targets/lte_build_oai/build
sudo -E ./lte-softmodem -O $OPENAIR_DIR/targets/PROJECTS/GENERIC-LTE-EPC/CONF/enb.band7.flexran.usrpb210.conf
```

If everything went smoothly, the FlexRAN controller should indicate that a new connection has been established and the COTS UE should be able to attach to the network as in the regular OAI scenario.
