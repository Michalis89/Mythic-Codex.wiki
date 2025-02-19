# 🔗 API Endpoints

This document outlines the API endpoints available in Mythic Codex. All API routes are implemented using **Next.js API Routes** under `pages/api/`.

---

## 📜 Character API

### 🛠 Get Character Data
- **Endpoint:** `/api/character`
- **Method:** `GET`
- **Description:** Fetch character data by ID.
- **Request Example:**
  ```bash
  GET /api/character?id=1234
  ```
- **Response Example:**
  ```json
  {
    "id": "1234",
    "name": "Eldrin the Mage",
    "class": "Wizard",
    "level": 5
  }
  ```

### 🛠 Create a New Character
- **Endpoint:** `/api/character`
- **Method:** `POST`
- **Description:** Create a new character.
- **Request Example:**
  ```json
  {
    "name": "Eldrin the Mage",
    "class": "Wizard",
    "race": "Elf",
    "level": 1
  }
  ```
- **Response Example:**
  ```json
  {
    "success": true,
    "id": "1234"
  }
  ```

---

## 🏹 Party API

### 🛠 Fetch Party Data
- **Endpoint:** `/api/party`
- **Method:** `GET`
- **Description:** Retrieve details about a party by ID.
- **Request Example:**
  ```bash
  GET /api/party?id=5678
  ```
- **Response Example:**
  ```json
  {
    "id": "5678",
    "name": "The Silver Blades",
    "members": ["1234", "5679", "6780"]
  }
  ```

### 🛠 Create a Party
- **Endpoint:** `/api/party`
- **Method:** `POST`
- **Description:** Create a new adventuring party.
- **Request Example:**
  ```json
  {
    "name": "The Silver Blades",
    "leaderId": "1234"
  }
  ```
- **Response Example:**
  ```json
  {
    "success": true,
    "partyId": "5678"
  }
  ```

---

## ⚔️ Combat API

### 🛠 Start a Combat Session
- **Endpoint:** `/api/combat`
- **Method:** `POST`
- **Description:** Initiates a combat encounter and assigns an initiative order.
- **Request Example:**
  ```json
  {
    "partyId": "5678",
    "enemies": [
      {"name": "Orc", "initiative": 12},
      {"name": "Goblin", "initiative": 8}
    ]
  }
  ```
- **Response Example:**
  ```json
  {
    "success": true,
    "combatId": "9876"
  }
  ```

---

## 🔐 Authentication API

### 🛠 User Login
- **Endpoint:** `/api/auth/login`
- **Method:** `POST`
- **Description:** Logs in a user and returns an authentication token.
- **Request Example:**
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword"
  }
  ```
- **Response Example:**
  ```json
  {
    "success": true,
    "token": "jwt_token_here"
  }
  ```

### 🛠 User Registration
- **Endpoint:** `/api/auth/register`
- **Method:** `POST`
- **Description:** Registers a new user.
- **Request Example:**
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword",
    "username": "DungeonMaster"
  }
  ```
- **Response Example:**
  ```json
  {
    "success": true,
    "userId": "9999"
  }
  ```

---

## 🎯 Future API Plans
- **Live Combat Updates** using WebSockets.
- **Spellcasting API** for managing spell slots.
- **Item & Inventory Management API.**

📌 **For API changes and discussions, refer to the [[GitHub Issues](https://github.com/yourusername/mythic-codex/issues)](https://github.com/yourusername/mythic-codex/issues) page.**