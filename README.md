🚨 ArcRevoke

ArcRevoke is a simple, secure utility built to help users revoke permissions and approvals on the Arc Network — especially for tokens and smart contracts — from a user-friendly interface.

🔒 ArcRevoke focuses on giving users control over their blockchain approvals, minimizing risks from excessive allowances or unwanted access.

🧠 What Is ArcRevoke?

ArcRevoke is a lightweight application that lets users:

View token approvals on Arc Network

Revoke permissions granted to smart contracts

Reduce exposure to potential exploits

Maintain control over asset approvals

It’s designed to be:
✔ easy to use
✔ transparent
✔ safe for all users interacting with Arc Network

🌐 Why It Matters

On blockchains (including Arc Network), users often grant token allowances to smart contracts. While this is necessary for interactions like swaps or staking, unused or unlimited approvals can be risky:

A malicious contract could drain permissions

Unintended over-approval could compromise funds

Users lose track of which addresses can access tokens

ArcRevoke simplifies this: letting users quickly clean up and limit approvals.

🚀 Features

🔍 Detect existing token approvals

✂️ Revoke one or multiple approvals

💡 User-friendly interface

🔐 Read-only until user signs actions

📡 Designed for the Arc Network ecosystem

📁 Project Structure
📦 arcrevoke
 ┣ 📂 api               # Optional API logic
 ┣ 📂 client            # Front-end UI
 ┣ 📂 server            # Back-end services (if applicable)
 ┣ 📂 shared            # Shared utilities and types
 ┣ 📄 package.json       # Dependencies and scripts
 ┗ 📄 README.md          # Project documentation

🧰 Tech Stack
Layer	Technology
Front-end	TypeScript + modern framework
UI	JavaScript/React/Vite
Blockchain	Arc Network integrations
API	REST or Web3 providers
Shared	Config and utilities

Customize this table if the stack changes — e.g., add WalletConnect, MetaMask, or other integrations.

🛠 Getting Started
📋 Prerequisites

Make sure you have the following installed:

Node.js (v16+)

npm or yarn

📥 Clone the repo
git clone https://github.com/madnessinvestor/arcrevoke.git
cd arcrevoke

📦 Install dependencies

Install all packages:

npm install
# or
yarn install

▶️ Run locally
npm run dev
# or
yarn dev


This starts the app in development mode.

📦 Useful Scripts
Script	Description
dev	Start in dev mode
build	Build for production
start	Start built app
lint	Run code quality checks
📝 How It Works

Connect wallet (e.g., via Arc-supported wallet)

The app scans for token approvals

User selects approvals to revoke

Revoke actions are signed by user

Network updates token allowances

Permissions are never stored — all action requires user signature.

📚 Security Notes

🔐 ArcRevoke is a client-side tool
🛡 No private keys are stored on servers
🔑 All transactions require explicit wallet signatures
📊 Always double-check the address you are revoking

🤝 Contributing

Contributions welcome!

Fork the project

Create a feature branch

Commit your changes

Open a Pull Request

📄 License

This project is open-source. You can add a license like MIT or Apache-2.0 depending on your preference.

👤 Author

Made by MadnessInvestor (Mad)
GitHub: https://github.com/madnessinvestor
