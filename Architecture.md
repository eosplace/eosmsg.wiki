The EOSMsg project is divided into two parts:
* contract
* client

The contract is written in C ++ and manages all messaging exchanges through the EOS network.

The client is written in HTML and Javascript. Data is stored in HTML5 Local Storage.

All DApps clients run in IFrames in isolation and use an API to communicate with EOSMsg itself. This API allows the signing of actions by DApps