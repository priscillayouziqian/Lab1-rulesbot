# 🎲 RulesBot (Completed Lab)

> A RAG-powered board game rules assistant — because "just read the rulebook" isn't always helpful at 11pm on game night.

This repository contains my completed implementation for **CodePath AI201 - Lab 1: RulesBot**. 

For the original starter code, detailed setup instructions, and project architecture, please refer to the official repository: 
👉 codepath/ai201-lab1-rulesbot-starter

## 🚀 My Implementations

In this project, I successfully implemented the core RAG pipeline:
* **Milestone 1 (Ingestion):** Implemented character-based sliding window chunking for board game rule books.
* **Milestone 2 (Retrieval):** Integrated ChromaDB for vector storage and semantic search, including distance-based filtering to drop low-relevance chunks.
* **Milestone 3 (Generation):** Used Groq (Llama 3) with strictly engineered system prompts to generate grounded answers with game citations, effectively eliminating AI hallucinations.
* **Specs:** Completed all design documents (`specs/`) detailing the architectural decisions.

## 📚 Rule Books Included
RulesBot is loaded with the official rules for:
* 🏔️ Catan (`catan.txt`)
* 🔍 Clue (`clue.txt`)
* 🎯 Codenames (`codenames.txt`)
* 🏦 Monopoly (`monopoly.txt`)
* 🦠 Pandemic (`pandemic.txt`)
* 🌍 Risk (`risk.txt`)
* 🚂 Ticket to Ride (`ticket_to_ride.txt`)
* 🃏 Uno (`uno.txt`)
# Lab1-rulesbot
