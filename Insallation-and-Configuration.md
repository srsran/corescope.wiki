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

## UE Configuration

UEs are created via the API (OpenAPI), which is provided by Corescope on localhost:8000. 

A tester Python script to spawn UEs can be found in: 

`/$HOME/corescope/examples/corescope-api-client/corescope-tester.py`. 

Using this script is outlined further in this [application note](Application-Note).


## USIM Configuration

The test script can be modified to adjust USIM parameters.
Enter valid credentials to attach to the mobile network.

```
ue_args.usim = dto_ue_args.DtoUeUsimArgs(
    # mode: Union[Unset, str] = "soft"
    # algo: Union[Unset, str] = "mil"
    # using_op: Union[Unset, bool] = False
    # op: Union[Unset, str] = ""
    # opc: Union[Unset, str] = "63bfa50ee6523365ff14c1f45f88737d"
    # imsi: Union[Unset, str] = "001010123456780"
    # imei: Union[Unset, str] = "353490069873310"
    # k: Union[Unset, str] = "00112233445566778899aabbccddeeff"
    # pin: Union[Unset, str] = ""
    # reader: Union[Unset, str] = ""
)
```

## APN Configuration
Parameters important for the NAS, such as APN configuration can be adjusted aswell.
The core network might require specific APN settings. Uncomment and edit the following lines:

```
ue_args.nas_5g = dto_ue_args.DtoUeNas5gArgs(
    # force_imsi_attach: Union[Unset, bool] = False
    # eia: Union[Unset, str] = "1, 2"
    # eea: Union[Unset, str] = "0, 1, 2"
    # pdu_sessions: Union[Unset, List[DtoUeNasPduSessionArgs]] = UNSET
    # ia5g: Union[Unset, str] = "1, 2"
    # ea5g: Union[Unset, str] = "0, 1, 2"
)
ue_args.nas_5g.pdu_sessions = list()

pdu_session_1 = dto_ue_nas_pdu_session_args.DtoUeNasPduSessionArgs()
pdu_session_1.apn_name = "internet"
ue_args.nas_5g.pdu_sessions.append(pdu_session_1)
```

## Optional: Generate Python code. 

The Python API code can by generated with [openapi-python-client](https://github.com/openapi-generators/openapi-python-client) and the following command. 
```bash
openapi-python-client generate --url http://localhost:8000/api-docs/oas-3.0.0.json
```