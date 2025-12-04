# Solana School - Completed Tasks

This repository contains all completed tasks from the **School of Solana** blockchain development course.

## 📚 Overview

This repository includes all assignments and projects completed during the Solana School program, demonstrating proficiency in:
- Solana blockchain fundamentals
- Rust programming for Solana
- Anchor framework development
- Solana Program development
- Frontend integration with Solana dApps
- On-chain state management and PDAs

## 📁 Repository Structure

### Task 1: Solana Fundamentals
**Directory:** `task1-ke7haav/`

Introduction to Solana core concepts, blockchain principles, and ecosystem understanding. This task focused on learning the fundamentals through a series of questions and exercises.

### Task 2: Rust Programming
**Directory:** `task2-ke7haav/`

Rust programming exercises including calculator implementations and shape calculations. This task helped build foundational Rust skills necessary for Solana development.

### Task 3: On-Chain Vault
**Directory:** `task3-ke7haav/`

An Anchor program implementing an on-chain vault system. Demonstrates account management, state persistence, and transaction handling on Solana.

### Task 4: Twitter-like dApp
**Directory:** `task4-ke7haav/`

A decentralized Twitter-like application built on Solana. Features include:
- Creating tweets
- Adding reactions (likes/dislikes)
- Commenting on tweets
- Account management using PDAs

### Task 5: Security & Best Practices
**Directory:** `task5-ke7haav/`

Security-focused task covering common vulnerabilities and best practices in Solana program development.

### Final Project: Task Manager dApp
**Directory:** `program-ke7haav/`

A complete decentralized task management application with:
- **Backend:** Anchor program deployed on Solana Devnet
- **Frontend:** React + TypeScript frontend deployed on Vercel
- **Features:** 
  - Personal task lists using PDAs
  - Create, complete, and delete tasks
  - Wallet integration (Phantom, Solflare)
  - Real-time on-chain updates

**Deployed Frontend:** [Task Manager dApp](https://taskmanager-qigvyxftb-ke7haavs-projects.vercel.app/)  
**Program ID:** `8N5ugPhfbeMakrLqnqoAFHnVdWwjGLWMrQZSw9Ajathk`

## 🛠️ Technologies Used

- **Rust** - Core programming language
- **Anchor Framework** - Solana development framework
- **TypeScript/JavaScript** - Testing and frontend development
- **React** - Frontend framework
- **Solana Web3.js** - Solana JavaScript library
- **Vite** - Build tool for frontend

## 📋 Prerequisites

To work with these projects, you'll need:

- [Rust](https://www.rust-lang.org/tools/install) (stable version)
- [Solana CLI](https://docs.solana.com/cli/install-solana-cli-tools) (v2.2.12)
- [Anchor Framework](https://www.anchor-lang.com/docs/installation) (v0.31.1)
- [Node.js](https://nodejs.org/) and npm/yarn
- A Solana wallet (Phantom, Solflare, etc.)

## 🚀 Getting Started

Each task directory contains its own README with specific setup instructions. Generally:

1. Navigate to the task directory
2. Install dependencies: `yarn install` or `npm install`
3. Build the project: `anchor build`
4. Run tests: `anchor test`

For the final project frontend:
```bash
cd program-ke7haav/frontend
npm install
npm run dev
```

## 📝 Notes

- All programs are deployed on Solana **Devnet**
- Sensitive files (keypairs, payer.json) are excluded from this repository
- Each task was originally cloned from private repositories and has been cleaned for public sharing
- Build artifacts and dependencies are excluded via `.gitignore`

## 📄 License

This repository contains educational work completed as part of the School of Solana program.

## 🙏 Acknowledgments

- **School of Solana** - For providing comprehensive blockchain development education
- **Ackee Blockchain** - Course organizers and instructors

---

**Note:** This repository is a collection of completed assignments and projects. Each task demonstrates different aspects of Solana development, from fundamentals to full-stack dApp creation.

