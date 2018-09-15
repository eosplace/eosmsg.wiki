In this tutorial, we show how to develop a DApp using the EOSMsg platform. 

We create a simple EOS wallet DApp. 
Our wallet can perform the following actions: 

* show the account balance
* transfer funds to another account.

Here is a screen shot of the final result:

<img src="https://pbs.twimg.com/media/DnB1IQaXoAITFPF.jpg:large" width="60%"/>


## Steps

* Step 1 - Write a JSON description file;
* Step 2 - Create the HTML;
* Step 3 - Initialize the javascript;
* Step 4 - Create the code to "show balance";
* Step 5 - Create the code  to perform a "transfer";
* Step 7 - Show links;
* Step 8 - Putting all together.

### Step 1 - Write a JSON description file

All DApps are described by a JSON file. This information is used to present the application within the user interface.

Here is the JSON file for our "simple wallet" project.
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

The `key` field identifies the DApp into EOSMsg platform. 
The field `image` is used to show a "card" in the user interface. By clicking on the card we ***run*** the DApp. For more details about the JSON fields please refer to the Wiki.

### Step 2 - Create the HTML

Our HTML/Javascript uses the following third party libraries:
* [Bootstrap](https://getbootstrap.com)
* [JQuery](https://jquery.com/)
* [EOSJS](https://github.com/EOSIO/eosjs)

#### The main HTML code
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>Simple Wallet</title>
    <!-- <link rel="shortcut icon" href="favicon.ico"> -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" 
      integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
    <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.3.1/css/all.css" 
      integrity="sha384-mzrmE5qonljUremFsqc01SB46JvROS7bZs3IO2EmfFsd15uHvIt+Y8vEf7N7fWAU" crossorigin="anonymous">
  </head>
  <body>    
    <div class="container-fluid">
      <!-- [[Balance div]] -->
      <hr/>
      <h3>You can use that form to make transfers</h3>
      <!-- [[Transfer form]] -->
      <hr/>
      <h3>All your transactions can be checked using the <a href="#">EOSFlare!</a></h3>
      
    </div>
    
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" 
       integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" 
       crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js" 
       integrity="sha384-ZMP7rVo3mIykV+2+9J3UJ46jBk0WLaUAdn689aCwoqbBJiSnjAK/l8WvCWPIPm49" 
       crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" 
       integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" 
       crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/eosjs@16.0.0/lib/eos.min.js" 
       integrity="sha512-vNyLnOEb7uFmEtVbLnyZQ9/k4zckM2Vu3jJOKq6XfWEVZG0yKcjDExVN4EQ7e3F+rePWRncMolI2xFi/3qo62A==" 
       crossorigin="anonymous"></script>
    <script src="eosmsg.js"></script>
    
  </body>
  <script>
     /*[[javascript to simple wallet]]*/  
  </script>
</html>
```
#### The Balance div

Below we can see the HTML snippet that enables the app to show the current balance in the account.
The actual value is populated inside of the `span` tag with the id named `balance`


```html
      <div class="jumbotron jumbotron-fluid">
	<div class="container">
	  <h1>Your balance is: <span id="balance"></span></h1>
	</div>
      </div>
```
#### The Transfer form

Below we list the form to manage the transfer from users account to another account. 

```html
      <form>
	<div class="form-row">
	  <div class="form-group col-md-6">
	    <label for="inputTo">To:</label>
	    <input type="text" class="form-control" id="inputTo" placeholder="To">
	  </div>
	  <div class="form-group col-md-6">
	    <label for="inputAmount">Amount (example: "1.0000 EOS"):</label>
	    <input type="text" class="form-control" id="inputAmount" placeholder="Amount">
	  </div>
	</div>
	<div class="form-group">
	  <label for="inputMemo">Memo:</label>
	  <input type="text" class="form-control" id="inputMemo" placeholder="Memo">
	</div>
	<a id="btnTransfer" class="btn btn-primary">Transfer</a>
      </form>
```

### Step 3 - Initialize the javascript

The code below is used to initialize the EOSJS Javascript library.
There are two functions from the EOSJS used in EOSMsg: 

* `getEOSHttpEndpoint()` 
This function returns the `endpoint` that EOSMsg used to connect to the EOS network.  

* `getEOSChainID()` 
This function returns the `chain id` from the network.

```javascript
    //// EOS ////////////
    var {			 
	format,			
	api,
	ecc,
	json,
	Fcbuffer
    } = Eos.modules;
    
    eosconfig = {
	httpEndpoint: getEOSHttpEndpoint(),
	chainId:  getEOSChainID(),
	broadcast: true,
	verbose: false,
    };
    
    eos = Eos(eosconfig);
```

Abaixo, a função `ready` do JQuery possibilita que o código na função passada como parâmetro
seja executado quando a página for carregado. Nesse caso a funcao `updateBalance` é chamada. 
Essa função obtem o balanço do usuário corrente e coloca o valor formatado no lugar corredo do html
para exibi-lo. 

```javascript
    $(document).ready(function() {
	updateBalance();
    });
```


### Code the "show balance"

O `updateBalance` inicialmente obtem qual a conta corrente utilizada pelo EOSMSg. Em seguida,
a chamada do EOSJS para obter o balanço é usada. Quando o balanço retorna corretamente, ele é escrito
na tag `span` com id `balance`.

```javascript
    function updateBalance() {
	var p = getCurrentAccount();
	
	eos.getCurrencyBalance("eosio.token", p)
	    .then(result => {
		console.log(result);
		$("#balance").html(result[0]);
	    });

	setTimeout(updateBalance, 5000);
    }
```

### Code the "transfer"

Abaixo temos como utilizar a função `transfer`. Essa é uma função assíncrona e o sucesso ou falha dessa chamada devem ser tratados.

```javascript
    $("#btnTransfer").click(function() {
	var to = $("#inputTo").val();
	var amount = $("#inputAmount").val();
	var memo = $("#inputMemo").val();

	transfer(to, amount, memo)
	    .then(result => {
		alert("Transfer successs");
	    })
	    .catch(exception => {
		alert(exception);
	    });

    });
```

### Show links

Abrir links diretamente no iframe não é permitido. Por isso o uso da função `openLink` é necessario. Abaixo temos como essa função é usado na Simple Wallet.

```javascript
    $("#linkEOSFlare").click(function() {
	var acc = getCurrentAccount();
	openLink("https://eosflare.io/account/" + acc, "_blank");
    });
```

### Puting all together

O código completo da DApp Simple Wallet pode ser encontrado [[aqui|https://github.com/eosplace/eosmsg/blob/master/simplewallet.html]].