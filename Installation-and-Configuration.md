# Installing and Configuring CoreScope

This section of documentation will outline how to download, install and configure CoreScope. 

## Dependencies
CoreScope requires both OAT++ and srsRAN, as well as their associated
dependencies to run correctly. The process for downloading and
installing these will be detailed here. OAT++ will need to be installed
before CoreScope, as it is required for CoreScope to compile correctly.

### OAT++

First, you will need to install [OAT++](https://oatpp.io/about/) for the
REST API that CoreScope uses. This can be done using the following
commands:

    git clone https://github.com/oatpp/oatpp
    cd oatpp
    mkdir build
    cd build
    cmake ..
    sudo make install 

Once this is complete you will need the OAT++ [Swagger
module](https://oatpp.io/docs/modules/oatpp-swagger/). This can be
downloaded and installed with the following commands:

    git clone https://github.com/oatpp/oatpp-swagger
    cd oatpp-swagger
    mkdir build
    cd build
    cmake ..
    sudo make install

## CoreScope Installation

To install CoreScope you will need to install these dependencies first,
and make sure they are up to date:

    sudo apt-get install cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev

CoreScope includes srsRAN as a submodule, this means you are not
required to have srsRAN pre-installed before building CoreScope. If you
already have srsRAN installed then it is recommended that you either run
CoreScope from the build folder (i.e. do not install it), or else create
a local install for CoreScope. This stops any possible conflicts with
other installations of srsRAN. For this example we will be running
CoreScope from within the build folder.

To download and build CoreScope use the following commands:

    git clone git@github.com:softwareradiosystems/corescope.git --recurse-submodules
    cd corescope
    mkdir build
    cd build
    cmake ../
    make -j $(nproc)
    make test -j $(nproc)

If you want to create a local install of CoreScope you can add the
following flag to the `cmake` command:

    cmake .. -DCMAKE_INSTALL_PREFIX=~/<install location>

## CoreScope Configuration

To configure CoreScope changes need to be made to the configuration
file. The AMF, N1C and GTP addresses need to be changed, as well as the
PLMN and TAC.

First, copy the configuration file to your home folder:

    corescope$ mkdir -p $HOME/.config/srsran
    corescope$ cp ./corescope/corescope.conf.example $HOME/.config/srsran/corescope.conf

The following addresses should be used for the AMF, N1C and GTP:

-   **AMF:** Outgoing IP of VM (e.g. 192.168.56.101)
-   **N1C:** IP of VM host-only adapter on local machine (e.g. 192.168.56.1)
-   **GTP:** IP of VM host-only adapter on local machine (e.g. 192.168.56.1)

> **Note:**
>
>   You can find these values using **ifconfig** and taking the IPs from the relvent network adapters. 

The PLMN and TAC also need to be changed in the config file to match the
values used in the Core. The following uses example values.

-   **TAC:** 0x01
-   **MCC:** 901
-   **MNC:** 70

The CoreScope configuration file should then look like the following:

    #####################################################################
    [gnb]
    gnb_id  = 0x19B
    name    = "srsgnb"
    cell_id = 0x01
    tac     = 0x01
    mcc     = 901
    mnc     = 70

    amf_addr      = 192.168.56.101
    gtp_bind_addr = 192.168.56.1
    n1c_bind_addr = 192.168.56.1
    #####################################################################

## UE Configuration (via API)

UEs are created via the API (OpenAPI), which is provided by Corescope on localhost:8000. 

A tester Python script to spawn UEs can be found in: 

`/$HOME/corescope/examples/corescope-api-client/corescope-tester.py`. 

Using this script is outlined further in this [application note](Application-Note).

## API 
Corescope provides you an API that on localhost:8000. This allows users to
explore the complete functionality of CoreScope and view live reports of metrics.
Different methods can be used to access the API. 

### Swagger UI
CoreScope has an integrated Web UI through the use of OAT++ and the
Swagger module. 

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

<img src=".imgs/swagger_ui.png" alt="swagger_ui" width="800"/>

## Code Generation 
Python API for CoreScope can be generated with the
[openapi-python-client](https://github.com/openapi-generators/openapi-python-client).

With CoreScope running, the following command can be used to generate
the code:

    openapi-python-client generate --url http://localhost:8000/api-docs/oas-3.0.0.json

This API code is already provided in the
`/corescope/examples/corescope-api-client` folder.

These applications can be used to spawn UEs and gNBs while CoreScope is
running to excercise the core as per the users needs.



