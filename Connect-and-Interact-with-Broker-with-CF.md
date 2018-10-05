### Registering the broker with a CF Environment
1. Find the password to the broker. You can run:
```
bosh int creds.yml --path /blockhead_broker_password
```
1. Find the url of the broker. 
```
bosh -d blockhead vms
```
1. Register the broker with the name blockhead

**Note** You must have the right permissions to run this command. Admin or Manager level.
```
cf create-service-broker blockhead admin <password> <url>
```
1. Enable access to the services. The following will enable access to all orgs and spaces
```
cf enable-service-access eth
```

### Provisioning and Binding a Service Instance
1. Create a Service
```
cf create-service eth geth-dev myEth
```
1. Bind service to an app
```
cf bind-service <app-name> myEth -c '{"contract_url":"https://raw.githubusercontent.com/swetharepakula/blockhead-broker-demo/master/poll.sol"}'
```

### Unbinding & Deprovisioning a Service Instance
1. Unbind the service from the app
```
cf unbind-service <app-name> myEth
```
1. Deprovision the service
```
cf delete-service myEth
```

### Unregistering the Broker
```
cf delete-service-broker blockhead
```