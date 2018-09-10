## signAndPush(action)

### Description

Request the sign and push of one action.

### Parameters

* **action**: action into eosjs format

### Return

Return a javascript promisse. 

### Example

```javascript
signAndPush({
        account: 'ctgbarbeting',
        name: 'claim',
        authorization: [{
          actor: "trumaedailha",
          permission: 'active'
        }],
        data: { name: "trumaedailha" }
      }).then(result => {
			console.log(result);
      }).catch(exception => {
			console.log("Claim error");
      });
```

## transfer(pto, pamount, pmemo) 

### Description

Request a token transfer. Use the `eosio.token` contract. 

### Parameters
* ***pto*** : account destination 
* ***pamount*** : token amount
* ***pmemo*** : description of transfer

### Return

Return a javascript promisse. 

### Example

```javascript
transfer("ctgbarbeting", "10.0000 EOS", "0,1,2").then(result => {
			console.log(result);
		}).catch(exception => {
			console.lo("Transfer error");
		});
```

## adjustIFrameHeigth(h) 

### Description

Adjust the height of iframe to ***h***.

### Parameters

* ***h***: height of iframe

### Return

none

### Example

```javascript
adjustIFrameHeigth(document.body.scrollHeight);
```

## getCurrentAccount() 

### Description

### Parameters

### Return

### Example

## getEOSHttpEndpoint() 

### Description

### Parameters

### Return

### Example

## getEOSChainID() 

### Description

### Parameters

### Return

### Example