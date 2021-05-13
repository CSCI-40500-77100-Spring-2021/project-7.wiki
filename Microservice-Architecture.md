# Wallet Microservice

## Diagram
![microservice-architecture](https://github.com/CSCI-40500-77100-Spring-2021/project-7/blob/main/images/microservice-architecture.png)

## Description

We chose to refactor the wallet functionality from our application. One of the features of STONKS is the ability to buy and sell stocks. This necessitates the creation of a wallet as users need to fund their wallets before they are able to conduct transactions (buying and selling).

## Communicating with the Wallet Microservice

### Requests from cURL

#### Return all user accounts from database using this curl command:

```curl -X GET http://18.191.207.224:5001/api/wallet/admin```

Expected Response:
```
[
  {
    "_id": "609c10e54e91e42834ceb777",
    "username": "cts",
    "usdBalance": -850,
    "createdAt": "2021-05-12T17:31:17.856Z",
    "updatedAt": "2021-05-13T04:20:38.095Z",
    "__v": 0
  },
  {
    "_id": "609c10f14e91e42834ceb77c",
    "username": "test5",
    "usdBalance": 1600,
    "createdAt": "2021-05-12T17:31:29.382Z",
    "updatedAt": "2021-05-13T04:20:35.999Z",
    "__v": 0
  },
]
```  

#### Create a new user account through this curl command by replacing \<INPUT YOUR DESIRED USERNAME HERE\>:

```curl --header "Content-Type: application/json" --request POST --data '{"username":"<INPUT YOUR DESIRED USERNAME HERE>"}' http://18.191.207.224:5001/api/wallet/create```


Example: 

```curl --header "Content-Type: application/json" --request POST --data '{"username":"curlAccount"}' http://18.191.207.224:5001/api/wallet/create```

Expected Response:
```
{
  "id": "609cada1496bf621025a30c5",
  "username": "curlAccount",
  "usdBalance": 0
}
```

#### Deposit specified amount of money to a user's account using this curl command; replace \<INPUT WALLET ID\> and \<INSERT DESIRED AMOUNT OF MONEY HERE\>:
```curl --header "Content-Type: application/json" --request PUT --data '{"id":"<INPUT WALLET ID HERE>", "usdAmount":"<INSERT DESIRED AMOUNT OF MONEY HERE>"}' http://18.191.207.224:5001/api/wallet/deposit```

Example:

```curl --header "Content-Type: application/json" --request PUT --data '{"id":"609c93978460b61b3a4f5010", "usdAmount":"100"}' http://18.191.207.224:5001/api/wallet/deposit```

Expected Response: 
```
{
  "id": "609c93978460b61b3a4f5010",
  "username": "xyz",
  "usdBalance": 350
}
```

#### Withdraw specified amount of money from a user's account using this curl command; replace \<INPUT WALLET ID\> and \<INSERT DESIRED AMOUNT OF MONEY HERE\>:
```curl --header "Content-Type: application/json" --request PUT --data '{"id":"<INPUT WALLET ID HERE>", "usdAmount":"<INSERT DESIRED AMOUNT OF MONEY HERE>"}' http://18.191.207.224:5001/api/wallet/withdraw```


Example:

```curl --header "Content-Type: application/json" --request PUT --data '{"id":"609c93978460b61b3a4f5010", "usdAmount":"50"}' http://18.191.207.224:5001/api/wallet/withdraw```

Expected Response: 
```
{
  "walletID": "609c93978460b61b3a4f5010",
  "username": "xyz",
  "usdBalance": 500
}
```
#### Delete a user's wallet using this curl command; replace \<INPUT WALLET ID\>:
```curl --header "Content-Type: application/json" --request DELETE --data '{"id":"<INPUT WALLET ID HERE>"}' http://18.191.207.224:5001/api/wallet/delete```

Example:

```curl --header "Content-Type: application/json" --request DELETE --data '{"id":"609caa4132bbd8012d8acfcf"}' http://18.191.207.224:5001/api/wallet/delete```

Expected Response:
```
{
}
```

## Wallet Microservice Characteristics

### Self Contained

The Wallet Service uses MongoDB to hold all wallet related data `{id, username, usdBalance}`. Only the Wallet Service has access to this database. There are no external dependencies.

### Lightweight

The Wallet Service expects application/json headers and responds with a json object.

### Implementation-independent

The Wallet Service uses MongoDB, a noSQL database, as opposed to PostgreSQL, which is used by our main application.

### Independently deployable

The Wallet Service can be updated and deployed independently from the main application. As the expected input is JSON and output is JSON, modifying the service's internal implementation would not cause any issues.

### Business-oriented

The Wallet Service is integral to the overall function of our application. One of our features is to allow users the ability to buy and sell stocks. To streamline the process, all transactions will take place in STONKS. Creating a centralized wallet reduces the external dependencies needed to pull bank account or funds from outside the application.

### Data Consistency

We did not encounter any issues in managing data consistency as only the Wallet Service has access to wallets. No other services have write nor read access.

## Service Calls

The main application's wallet component calls each endpoint as necessary.
We implemented the relevant CRUD functions:

```
Create - /api/wallet/create
Read - /api/wallet OR /api/wallet/admin
Update - /api/wallet/deposit
Update - /api/wallet/withdraw
Delete - /api/wallet/delete
```

Data flows as follow:

User Input => Main Application <=> Wallet Component <=> Wallet Service <=> Wallet Database