# Dashboard

## pages/Auth

* Authentication
* 2fa
* passwords related pages 

## pages/Control
* Policies CRUD
* Security rules

## Pages/Monitor
* Authentication logs
* Recorded sessions 
* Monitor/Join live sessions

## pages/My (Non-Admin)
User Account settings
User Device settings (device enroll/remove)

## pages/TrasaGWConsole
* RDP access console
* SSH access console

## pages/Providers (admin only)

* User and Service provides (LDAP, Windows AD, Cloud Providers)
* Vault / Secret Storage initialization/unlock
* Certificate Authority (SSH and HTTP)




## pages/System (admin only)
* Inapp Trail (audit log)
* Email settings
* FCM settings
* Organization Settings


## pages/Services (admin only)
* Service Crud
* Service Groups
* Service Settings/ integration
* Service Access Maps
* Save/View Service credentials in vault


## pages/User
* User CRUP
* User Groups


## pages/Overview
* Access Stats/Graphs
* Resource Stats/Graphs
* System information


## Assets
* Static files/ images

## Layout
* Themes
* Navigators 
* Headers 





# Server
It contains TRASA backend and proxy server

## accessproxy
* SSH access proxy
* RDP access proxy
* HTTP access proxy


## models/
Global structs which exist across different packages and database models.


## api.go
It contains all the HTTP API routes definitions

## middlewares/
Http middlewares.
* Authentication validator
* Authorization validator

## utils/
Utility functions


## server/api/
HTTP handlers and backend logic behind the APIs


## server/api/accesscontrol
It contains all the policy checking logic 
* Check basic policy
* Check ad hoc policy
* Check device policy



## server/api/accessmap
Access maps are mapping of service and user with a privilege.
This package contains CRUD operations of this map.

## server/auth
Authentication and 2fa

### server/auth/serviceauth
It handles authentication requests from native 2fa agents and devices.
* Agent Login
* Radius Login


### server/auth/tfa
Second factor authentication logic
* U2F Push notification
* TOTP
* Hardware token


## server/api/devices
Device (Workstation and mobile) CRUD.
* Register
* Trust devices
* Remove devices
* Update device hygiene



## server/api/groups
User group and service group CRUD
* Create 
* Add/remove users/services
* Remove


## server/api/logs
* Create auth logs structs
* Save authlogs in db
* Upload Session logs to minio
* Get  Live session list from redis.


## server/api/my (Non-Admin)
Account,accessible services, devices etc. of a particular user. 

* Account details
* Download private key
* Change password
* Accessible services list
* Adhoc request
* Enroll new devices 
* View personal authlog


## server/api/notif
* Emails
* Push notifications
* In App notifications

## server/api/policies
Policy CRUD.

## server/api/providers
Third party providers/plugins 
* Certificate Authority
* service providers
* User providers ,LDAP
* Vault / Secret store

## server/api/redis
Redis crud for temporary storage


## server/api/services
* Service crud
* Service configuration / integration keys 
* Service credentials 
* Service host keys and certificates


## server/api/stats
Stats and aggregation APIs of auth events, devices etc

## server/api/system
* System settings
* Security rules
* Email settings
* FCM settings

## server/api/users
User CRUD and user password policy














