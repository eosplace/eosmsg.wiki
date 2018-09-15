The EOSMsg project is composed of  two modules:
* contract
* client

The contract is written in C ++, runs inside of the EOS network and manages all messaging exchanges through network transactions.

The client is an HTML/Javascript program that provides the user interface and the high-level business logic. We store data in the HTML5 Local Storage.

All DApps clients run inside IFrames in isolation and use a custom API to communicate with EOSMsg itself. This API allows "action signing" from inside of the DApps.