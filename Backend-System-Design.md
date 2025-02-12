
## Overview
![syncra-backend-design](https://github.com/user-attachments/assets/4697a0cf-d55c-4027-a181-18ad93227389)

This is the current and projected design of the Syncra backend. `Code` in any form is referred to as any code that the backend produces

## Development-CI/CD
- Code is developed and tested via VSCode or preferred IDE/Code editor
- Pushed to GitHub, where the following actions occur:
    - If pushed to `dev` branch or feature branch makes pull request to dev branch, code is tested for linting and formatting
    - If dev code integrated into production code, the `main` branch, code is made into a production Docker image and deployed to server with updated changes via `Github Actions` .
## API Server(s)
- Backend can have any amount of server running at one time to handle large or small loads of requests. The preferred amount is 3.
- Servers will handle all incoming API requests, including authentication, database queries, etc.
- Servers will be accessed via a load balancer and not directly from the client (mentioned in Load Balancer).
### Database Query
If a request is made to access the database, the server will make either request:

### Via Prisma (Which uses its own query bridge)
- Prisma is an ORM that has a way of accessing the database and sending the information back through its query bridge. It's mentioned because this process can become slower with more requests.
- If the database is queried, it should send the response also the cache to ensure the next process.
### Via Caching (in Progress)
- To prevent bottlenecking in the database query, the server will first check to see if the query was created as a cache via Redis. 
- This makes querying the database a faster process, as data stored in the cache never has to make a query to the database.
- Check will be made to ensure the cache never hits full.


## Logging and Monitoring
Tools like Prometheus or Sentry should be established as a separate service to monitor the health and status of each API server. If there's any errors, it should be sent to the alerts/monitoring service.



## Alerts and Messaging
Alerts and Messaging is a service that handles sending alerts and messages to both the client and developer team.

### Alerts to Client
If there's any downtime that should affect user experience, a high-level notification should be sent to the user expressing that the problem is being handled.

### Alerts to Developers
Alerts from `Logging and Monitoring` that's sent to this service should send a diagnostics report via the preferred project management software. Then the following steps should occur:

- An issue should be created in `GitHub Issues` 
- Developers will recreate the issue, separate from production, and repeat the `Development -CI/CD` process
- The entire process starts over.


### Messaging / Push Notifications
Updates to user accounts, promotions, etc. will be sent directly to clients 

## Debugging / Feature Requests
- Any bugs, issues, or new features should be communicated and automated through GitHub and our various Project management platforms
- This starts us back at the beginning 
---

## Not Specific to Backend
### Client
Clients can use UI devices such as mobile and desktop/laptop to interact with Syncra. Their actions kickstart the backend process



### Load Balancer
When a client makes a request, they will not communicate directly to the server. Instead, a load balancer and reverse proxy system, known as `nginx` , will perform the following processes:

- Take in incoming requests from either client
- Relay the message to any given server using a specific algorithm (i.e. round robin, weighted performance, etc.)
- After the server has processed the request, the response is sent back through nginx to the client on the server's behalf.
- This means all requests and responses will be handled by nginx, and the client will never know the IP addresses or have any interactions with our backend servers
