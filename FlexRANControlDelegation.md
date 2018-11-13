# Using FlexRAN control delegation for downlink scheduling

In this tutorial we present the control delegation capabilities of FlexRAN for the case of downlink scheduling. This tutorial assumes that you are already familiar with building and running simple scenarios with one or more UEs over FlexRAN. 

## Overview of control delegation

The FlexRAN agents are composed of a number of Virtual Subsystem Functions (VSFs) that are responsible for the various control operations performed over the RAN (e.g. downlink/uplink scheduling, mobility management etc). These VSFs can either provide concrete implementations of control operations (e.g. a MAC scheduler) or act as dummy local stubs (proxies) of control functions running as applications on top of the FlexRAN Master controller. The controller can swap VSFs dynamically at runtime and modify their execution parameters by sending FlexRAN protocol messages that designate the changes in the control plane configuration using YAML syntax. By exploiting this capability, FlexRAN provides a control delegation feature, where the FlexRAN Master controller can decide whether some control function needs to run centrally or locally depending on the network conditions and the requirements of the control logic (e.g. global vs local network view).

## Control delegation for downlink scheduling

In this tutorial, we look at the concrete use case of control delegation for downlink scheduling. More specifically, we show how we can build and run a centralized downlink scheduler as an application over the FlexRAN Master controller and how we can delegate the control of downlink scheduling to a FlexRAN agent. These two control options are presented in the figure below.
![sched](https://github.com/fon/flexran-sdran/blob/master/img/sched.png)
On the left side, the master controller is responsible for the scheduling of the base stations. A scheduling application makes the scheduling decisions and sends them to the agents using the FlexRAN protocol. At the agent side, a dummy downlink scheduling VSF is running, that simply fetches the scheduling decisions sent by the controller and forwards them to the data plane.

On the right hand of the figure, the master controller delegates the downlink scheduling control to the agents. In this case, the VSF running at the agent-side is responsible to make the scheduling decisions without relying on the master controller. The scheduling decisions are made locally and are pushed to the data plane of the base station. The scheduling scheme can change between centralized and local dynamically at runtime through the master controller.

### Switching between local and central scheduling

We first look at how we can switch between the local and the centralized downlink scheduling scheme  using the REST API provided by FlexRAN.

We assume that we have a running instance of FlexRAN following the instructions found in [this](FlexRANwithCOTSUE) tutorial. If the FlexRAN controller is running using its default parameters, requests can be made to the northbound REST API in port 9999. By default, FlexRAN is running with downlink scheduling delegated to the agents. In order to change the scheduling scheme to be centralized, we simply need to issue the following command from a terminal at the controller host:

```shell
$ curl -X POST http://localhost:9999/dl_sched/1`
```

A message is displayed at the agent side, designating that downlink scheduling is now performed by the master controller. To switch back to the local scheduling scheme, we simply need to issue the following command:

```shell
$ curl -X POST http://localhost:9999/dl_sched/0`
```

### Control delegation with custom downlink scheduling VSFs

We now look into the more advanced topic of how to create new custom VSFs, how to compile them and how to load them to running agents using the FlexRAN master controller.

TODO

### Dynamically changing the parameters of a running VSF

TODO