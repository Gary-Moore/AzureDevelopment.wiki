# Useful commands for use with the Azure CLI

## General

Login to azure

```
az login 
az login -u <username> -p <password>
```

login with service principal

```
az login --service-principal -u <user> -p <password-or-cert> --tenant <tenant>
```

Set Subscription

`az set subscription`

## VM management

Search for VM images

```
az vm image list -all <search term> -o table
```
