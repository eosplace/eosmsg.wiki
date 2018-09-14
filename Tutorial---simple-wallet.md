That tutorial shows how developing a dapp using the EOSMsg platform. 
Here we will develop a simple eos wallet. Our simple wallet can: 

* show the account balance; And 
* make funds transfer to another account.
<img src="https://pbs.twimg.com/media/DnB1IQaXoAITFPF.jpg:large" width="60%"/>

## Steps

1. Write a JSON description;
1. Build the HTML;
1. Initialize the javascript;
1. Code the "show balance";
1. Code the "transfer";
1. Show links;
1. All together.

### Write a JSON description

All DApps must be described by one JSON file.

For our simple wallet, that JSON is used.
```JSON
{
	"key": "simplewallet", 
	"name" : "SimpleWallet",
        "description" : "Simple EOS Wallet",
        "author" : "eos.place",
        "contenturl" : "simplewallet.html",
        "image" : "https://cdn.shopify.com/s/files/1/0012/7510/1295/products/cowather_simple_wallet_1_300x300.jpg",
        "dappversion" : "0.1",
        "version" : 1,
        "support": true,
        "remote" : true
}

```
The `key` is a very important field. It identifies the DApp into EOSMsg platform. The field `image` is used into the card to ***run*** the DApp. More details about the JSON fields are in Wiki.

### Build the HTML

Our HTML/Javascript is made with:
* [Bootstrap](https://getbootstrap.com)
* [JQuery](https://jquery.com/)
* [EOSJS](https://github.com/EOSIO/eosjs)

### Initialize the javascript

### Code the "show balance"

### Code the "transfer"

### Show links

### All together



