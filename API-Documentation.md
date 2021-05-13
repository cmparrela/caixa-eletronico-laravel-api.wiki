Welcome to the caixa-eletronico-laravel-api wiki!

# Caixa Eletronico



## Indices


* [User](#user)

  * [Create](#1-create-2)
  * [Delete](#2-delete-1)
  * [Get all](#3-get-all)
  * [Show](#4-show)
  * [Update](#5-update)

* [Account](#account)

  * [Create](#1-create)
  * [Delete](#2-delete)
  * [Get all by user](#3-get-all-by-user)

* [Transaction](#transaction)

  * [Create](#1-create-1)
  * [Get all](#2-get-all)
  * [Get by account](#3-get-by-account)


--------

## User


### 1. Create


***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost/users
```

***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/json |  |



***Body:***

```js        
{
   "name": "fulano",
   "cpf": "18371727143"
}
```



### 2. Delete



***Endpoint:***

```bash
Method: DELETE
Type: 
URL: http://localhost/users/2
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 3. Get all



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/users
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 4. Show



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/users/2
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 5. Update



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost/users/2
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/x-www-form-urlencoded |  |



***Body:***

```js        
{
   "name": "Ciclano",
   "cpf": "25827485446"
}
```


## Account



### 1. Create



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost/users/1/accounts
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/x-www-form-urlencoded |  |



***Body:***

```js        
{
   "type":"checking",
   "balance":10
}
```



### 2. Delete



***Endpoint:***

```bash
Method: DELETE
Type: 
URL: http://localhost/accounts/11
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 3. Get all by user



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/users/1/accounts
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



## Transaction



### 1. Create



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost/transactions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/json |  |



***Body:***

```js        
{
	"type": "withdrawal",
	"value": 50,
	"account_id": 1
}
```



### 2. Get all



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/transactions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 3. Get by account



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/transactions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



***Query params:***

| Key | Value | Description |
| --- | ------|-------------|
| account_id | 1 |  |






---
[Back to top](#caixa-eletronico)
> Made with &#9829; by [thedevsaddam](https://github.com/thedevsaddam) | Generated at: 2021-05-12 23:25:13 by [docgen](https://github.com/thedevsaddam/docgen)
