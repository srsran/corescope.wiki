# Testing with CoreScope

CoreScope combines the gNodeB and UE components of srsRAN for the purposes
of exercising 5G core networks, without the need for RF-hardware. It does
this by emulating control and data RAN traffic identical to that generated 
by real UE and eNodeB/gNodeB devices. CoreScope is 5G SA ready.

It\'s main use-cases are to:

-   Exercise core network functionality and analyze key performance
    metrics to quickly detect and resolve problems.
-   Rapidly identify network misconfigurations and highlight
    bottlenecks.
-   Test for security vulnerabilities and easily integrate CoreScope
    with third-party tools using our non-proprietary logging and
    packet capture outputs.

## Introduction
In this application note we will connect CoreScope to a 3rd-party 5G
core, namely Open5GS, to exercise and test the core. We will do this
without RF-hardware, and use Open5GS in a virtual environment. All of
this will be done locally, on one machine.

### Open5GS
Details on how to download and install this VM and Open5GS can be found
[here](https://kkohls.org/guides_open5gs.html).

Open5GS runs on a virtul machine through VirtualBox. Some configuration of the VM and VirtualBox is required
such as setting up the network adapter, and ensuring TUN devices are configured. 

## Testing the Core
To exercise the core network using CoreScope, Open5GS needs to be
running on the VM, CoreScope should then be run from your local machine.
It will automatically connect to the core. Once the connection has been
made tests can be run to exercise the core.

### Running CoreScope 
First make sure the core is running. If not, CoreScope will be unable to
register.

To run CoreScope, navigate to the build folder and run CoreScope with
the following command:

    cd corescope/build/corescope/src 
    sudo ./corescope 

CoreScope should now run and automatically connect to the core. You
should see something similar to the following in the console running
CoreScope:

    === CoreScope started ===
    API server running on port 8000
    PDU Session Establishment successful. IP: 10.45.0.3

> **Note:**
>
>   If you run CoreScope and receive error messages, check that the IPs, the
>   PLMN and the TAC are consistent between the core and CoreScope. If needs
>   be, edit the config files and restart both the core and CoreScope.

### Example Test Application
To quickly test the connection, CoreScope comes with a python test
application called `corescope-tester.py`. This aims to demonstrate a
simple test, by adding a UE, and pinging the core.

First, locate the file where it is stored in the corescope folder:

    cd examples/core-scope-api-client

Now configure the application so that is uses the correct IP for the
core. This is done on **line 13** of the source code, it should look
like the following:

    client = Client(base_url="http://127.0.0.1:8000", timeout=5)


The tester can now be run:

    ./corescope-tester.py 



You should see the following in the console once the test has run
successfully:

    Adding UE
    Added UE with ue_id 0
    Switching UE on
    Sending data over tun interface...
    PING 10.45.0.1 (10.45.0.1) from 10.45.0.3 tun_ue_0: 56(84) bytes of data.
    64 bytes from 10.45.0.1: icmp_seq=1 ttl=64 time=0.541 ms
    64 bytes from 10.45.0.1: icmp_seq=2 ttl=64 time=0.601 ms
    64 bytes from 10.45.0.1: icmp_seq=3 ttl=64 time=0.460 ms

    --- 10.45.0.1 ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 2031ms
    rtt min/avg/max/mdev = 0.460/0.534/0.601/0.057 ms
    Sleeping for a while

CoreScope will automatically add a TUN/TAP interface for each
successfully connected UE, which then allows it to send traffic to the
network.

## Swagger UI
CoreScope has an integrated Web UI through the use of OAT++ and the
Swagger module. This allows users to explore the complete functionality
of CoreScope and view live reports of metrics.

It can be accessed via your web broswer by visiting
`http://localhost:8000/swagger/ui` while CoreScope is running.

The following functions are currently supported:

-   **GET/corescope​/api​/gnb​/{gnbId}​/status** =\> Get gNodeB status
    by gnbID
-   **GET/corescope​/api​/gnb​/{gnbId}​/config** =\> Get gNodeB
    current configuration by gnbID
-   **POST/corescope​/api​/gnb​/{gnbId}​/ue** =\> Create a UE at a
    gNodeB.
-   **GET/corescope​/api​/gnb​/{gnbId}​/ue​/{ueId}** =\> Gets the
    current UE configuration
-   **GET/corescope​/api​/gnb​/{gnbId}​/ue​/{ueId}​/status** =\> Gets
    the current UE status
-   **PUT/corescope​/api​/gnb​/{gnbId}​/ue​/{ueId}​/status** =\>
    Update UE Status (Switch on and off)

When you launch the UI you should see the following:

<img src=".imgs/swagger_ui.png" alt="ui" width="800"/>


## Further Functionality
Python API for CoreScope can be generated with the
[openapi-python-client](https://github.com/openapi-generators/openapi-python-client).

With the WebUI running, the following command can be used to generate
the code:

    openapi-python-client generate --url http://localhost:8000/api-docs/oas-3.0.0.json

This API code is already provided in the
`/corescope/examples/corescope-api-client` folder.

These applications can be used to spawn UEs and gNBs while CoreScope is
running to excercise the core as per the users needs.

## Optional: Generate Python code. 

The Python API code can by generated with [openapi-python-client](https://github.com/openapi-generators/openapi-python-client) and the following command. 
```bash
openapi-python-client generate --url http://localhost:8000/api-docs/oas-3.0.0.json
```

## Adding the UE

```
add_ue_data: Response[dto_ue_id.DtoUeId] = create_ue.sync_detailed(
    client=client, gnb_id=0, json_body=ue_args)
```

Limitations
-----------

Troubleshooting
---------------
