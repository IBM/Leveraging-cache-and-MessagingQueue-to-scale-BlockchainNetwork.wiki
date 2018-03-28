Welcome to the controlling-flow-ofRequests-toBlockchain-using-Redis-and-RabbitMQ wiki!

# Short Name

Integrate RabbitMQ and Redis Cluster with a Blockchain Network

# Short Description

Control flow of requests to Blockchain network using RabbitMQ and Redis Cluster.

# Offering Type

Emerging Tech - Blockchain

# Introduction

Congrats! You have made it to the fourth in a series of patterns that teaches a developer how to get up and get going creating a Blockchain application using Fabric-Node-SDK. Now that you know how to create the network and define operations that can be done on the network you are ready to learn how to integrate RabbitMQ and Redis Custer to scale your Blockchain application. Let's get started with optimizing our blockchain application to handle a large number of requests.

# Authors

By Ishan Gulhane

# Code
https://github.com/IBM/controlling-flow-ofRequests-toBlockchain-using-Redis-and-RabbitMQ

# Demo

N/A

# Video

In progress

# Overview

In this pattern, we will configure Redis and RabbitMQ cluster in our application architecture. With the direct use of REST API calls, it is not possible to control the number of requests sent to blockchain network, this might cause errors such as read/write conflicts etc. In order to control the flow of request sent to blockchain network and scale our application, we will do 2 things 1) use RabbitMQ cluster with 3 nodes consisting of mirrored queues to order the user requests and then 2) use Redis cluster with 6 nodes (3 master and 3 slaves) where results of execution are stored for a short duration. In the architecture diagram, we have the RabbitMQ producer present in API containers that queue the requests to the RabbitMQ cluster.  The RabbitMQ consumers is also configured with an instance of Fabric-Node-SDK in Task execution containers to consume the requests from users and send it blockchain network for execution.


# Flow

![Architecture1](https://github.com/IBM/controlling-flow-ofRequests-toBlockchain-using-Redis-and-RabbitMQ/blob/master/images/arch.png)

1. Creating and Starting the Blockchain Application
2. Performing transactions on Blockchain Network
3. Viewing results and transaction blocks created in blockchain network

# Included Components
  * [Hyperledger Composer](https://hyperledger.github.io/composer/introduction/introduction.html?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)
  * [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)
  * [Go](https://golang.org/)
  * [Docker](https://www.docker.com/get-docker)
  * [Docker Compose](https://docs.docker.com/compose/overview/)
  * [Node.js & npm](https://developer.ibm.com/code/technologies/node-js/)
  * [npm](https://www.npmjs.com/package/nvm)

# Technology

* [Blockchain](https://developer.ibm.com/code/technologies/blockchain/)
* [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)

# Links

* [Create your first Blockchain network using Hyperledger Composer](https://developer.ibm.com/code/journey/build-a-blockchain-network/)
* [Integrate your Blockchain with anything using Hyperledger Composer and NodeRed](https://medium.com/@CazChurchUk/integrate-your-blockchain-with-anything-using-hyperledger-composer-and-nodered-4226676f7e54)
* [Hyperledger Fabric](https://www.ibm.com/blogs/blockchain/category/blockchain-developers/hyperledger-fabric/)
* [Accelerating time to value](https://www.ibm.com/blogs/insights-on-business/government/fabric-composer-accelerating-blockchain-time-value/)
* [Create a To-do list using Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/create-a-to-do-list-app-using-blockchain/)
* [Deploy an Asset Transfer App on Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/deploy-an-asset-transfer-app-using-blockchain/)
* [Decentralized energy with Hyperledger Composer](https://developer.ibm.com/code/journey/decentralized-energy-hyperledger-composer/)



# Blog Post

In progress
