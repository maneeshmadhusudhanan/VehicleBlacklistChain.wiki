# Welcome to the VehicleBlacklistChain wiki!


🚗 Project Overview

Title: VehicleBlacklistChain
Tagline: "Tamper-proof vehicle blacklisting and recovery system using Hyperledger Fabric."

Why this Project?

> Ensure secure, transparent, and decentralized blacklisting of stolen vehicles. The platform facilitates seamless interaction between Manufacturers, Dealers, and Motor Vehicle Departments (MVD), leveraging blockchain's immutability.


Key Highlights

Blockchain-powered trust with Hyperledger Fabric.

Role-based access using MSP IDs.

Live event tracking with VehicleBlacklistedEvent and VehicleRecoveredEvent.

Full vehicle audit history using Fabric’s ledger.


Who is this for?

Auto Manufacturers

Dealerships

Government Transport Bodies (MVD)

Blockchain Developers / Enthusiasts




🛠️ Prerequisites

Tools:

Docker + Docker Compose

Hyperledger Fabric v2.4.8

MiniFab

Go (v1.18 or above)


Knowledge:

Blockchain & Smart Contracts

Hyperledger Fabric Ecosystem

GoLang Basics



---

⚙️ Setup & Installation

# Launch Fabric Network
minifab netup -s couchdb -e true -i 2.4.8 -o manufacturer.auto.com

# Create & Join Channel
minifab create -c autochannel
minifab join -c autochannel
minifab anchorupdate

🧩 Chaincode Deployment

Place your VehicleBlacklistContract inside chaincode/.

Deploy using MiniFab or Fabric CLI commands.



---

⚡ Quick Start

./start_network.sh         # Start Hyperledger Fabric Network
./deploy_chaincode.sh     # Deploy Chaincode
node app.js               # Run your client app


---

🎬 Demo Walkthrough

Example Flow:

1. Create Vehicle



peer chaincode invoke -n vehiclecc -c '{"function":"CreateVehicle", ...}'

2. Report Stolen



peer chaincode invoke -n vehiclecc -c '{"function":"ReportStolen", ...}'

3. Recover Vehicle



peer chaincode invoke -n vehiclecc -c '{"function":"RemoveFromBlacklist", ...}'


---

## ✅ Testing & Validation

Write unit tests using mockstub

Validate:

Access control via MSP

Chaincode functions

Event emission and ledger updates
## 
