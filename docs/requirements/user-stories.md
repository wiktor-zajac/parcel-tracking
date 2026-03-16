# User Stories

## External system

### [US 1.1]

As a External System
I want to be able to create parcels through API and get the parcel tracking number
so that I can start the logistic process and to give my customer an parcel tracking number.

External System could be an e-commerce store, or other company that uses our system for sending parcels.

## Courier

### [US 2.1]

As a Courier
I want to be able to scan the parcel
so that I can change it's status in the system.

### [US 2.2]

As a Courier
I want to be able to send multiple retries of requests
so that each retry won't result in multiple updates to the parcel history.

## Client

### [US 3.1]

As a Client
I want to be able to enter my parcel tracking number
so that I instantly get it's current status.

### [US 3.2]

As a Client
I want to be able to enter my parcel tracking number
so that I can get it's full chronological history.

## System

### [US 4.1]

As a System
I want to be able to asynchronously update Read DB after each Courier scan
so that Client's requests don't overwhelm the Write DB (main DB).

### [US 4.2]

As a System
I want to be able to automatically send notifications when package is delivered
so that Client is informed about theirs parcel.

### [US 4.3]

As a System
I want to be able to postpone failed notification attempts and place them in queue
so that they can be sent later when possible.
