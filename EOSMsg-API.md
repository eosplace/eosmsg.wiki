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

## adjustIFrameHeight(h) 

### Description

Adjust the height of iframe to ***h***.

### Parameters

* ***h***: height of iframe

### Return

none

### Example

```javascript
adjustIFrameHeight(document.body.scrollHeight);
```

## getCurrentAccount() 

### Description

Get the EOSMsg current name account.

### Parameters

none

### Return

string

### Example

```javascript
var p = getCurrentAccount();
```

## getEOSHttpEndpoint() 

### Description

Get the EOS endpoint used by EOSMsg

### Parameters

none

### Return

string

### Example

```javascript
var p = getEOSHttpEndpoint();
```

## getEOSChainID() 

### Description

Get the EOS chain id used by EOSMsg

### Parameters

none

### Return

string

### Example

```javascript
var p = getEOSChainID();
```
## getPublicKey()

### Description

Get the public key of the current private key on EOSMsg

### Parameters

none

### Return

string

### Example

```javascript
var p = getPublicKey();
```







## openLink(purl, ptarget)

### Description

Open a link (***purl***) on a target (***ptarget***)

### Parameters

* ***purl***: URL to open
* ***ptarget***: where the url must be open

### Return

none

### Example

```javascript
openLink("https://www.google.com/", "_blank");
```