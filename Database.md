# 🗃️ Database Schema

This document outlines the database schema for **Mythic Codex**, structured for efficient character management, party tracking, and combat encounters.

---

## 📜 Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    username TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);
```
- **Stores user information.**
- **Passwords are hashed for security.**
- **Indexes:** `email`, `username` (for quick lookups).

---

## 🎭 Characters Table
```sql
CREATE TABLE characters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    class TEXT NOT NULL,
    race TEXT NOT NULL,
    background TEXT,
    level INT DEFAULT 1 CHECK (level >= 1),
    strength INT CHECK (strength BETWEEN 1 AND 30),
    dexterity INT CHECK (dexterity BETWEEN 1 AND 30),
    constitution INT CHECK (constitution BETWEEN 1 AND 30),
    intelligence INT CHECK (intelligence BETWEEN 1 AND 30),
    wisdom INT CHECK (wisdom BETWEEN 1 AND 30),
    charisma INT CHECK (charisma BETWEEN 1 AND 30),
    created_at TIMESTAMP DEFAULT NOW()
);
```
- **Stores individual characters and their attributes.**
- **References `users` to link each character to a player.**
- **Constraints:** `CHECK` on attributes to ensure valid D&D stat ranges.
- **Indexes:** `name`, `class`, `race`.

---

## 🔥 Triggers & Stored Procedures
### Auto-Increase Level When XP Reaches Threshold
```sql
CREATE FUNCTION level_up_character() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.experience_points >= 1000 * NEW.level THEN
        NEW.level := NEW.level + 1;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_level_up
BEFORE UPDATE ON characters
FOR EACH ROW EXECUTE FUNCTION level_up_character();
```
- **Automatically increases character level when XP surpasses a threshold.**

### Log Combat Actions
```sql
CREATE FUNCTION log_combat_action() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO combat_logs (combat_id, character_id, action, result, timestamp)
    VALUES (NEW.combat_id, NEW.character_id, NEW.action, NEW.result, NOW());
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_combat_log
AFTER INSERT ON combats
FOR EACH ROW EXECUTE FUNCTION log_combat_action();
```
- **Automatically logs combat actions when a new combat entry is added.**

---

## 🏹 Parties Table
```sql
CREATE TABLE parties (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT UNIQUE NOT NULL,
    created_by UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW()
);
```
- **Tracks different adventuring parties.**
- **Each party is created by a user (DM).**
- **Indexes:** `name`, `created_by`.

---

## 🎲 Party Members Table
```sql
CREATE TABLE party_members (
    party_id UUID REFERENCES parties(id) ON DELETE CASCADE,
    character_id UUID REFERENCES characters(id) ON DELETE CASCADE,
    PRIMARY KEY (party_id, character_id)
);
```
- **Links characters to parties.**
- **Supports multiple characters in a party.**
- **Indexes:** `party_id`, `character_id`.

---

## ⚔️ Combat Encounters Table
```sql
CREATE TABLE combats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    party_id UUID REFERENCES parties(id) ON DELETE CASCADE,
    encounter_name TEXT,
    started_at TIMESTAMP DEFAULT NOW()
);
```
- **Stores combat encounters and associates them with a party.**
- **Indexes:** `party_id`, `encounter_name`.

---

## 💰 Economy & Trade System (Planned Feature)
```sql
CREATE TABLE economy (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    character_id UUID REFERENCES characters(id) ON DELETE CASCADE,
    gold INT DEFAULT 0 CHECK (gold >= 0),
    silver INT DEFAULT 0 CHECK (silver >= 0),
    copper INT DEFAULT 0 CHECK (copper >= 0)
);
```
- **Manages character wealth and in-game economy.**
- **Indexes:** `character_id`.

---

## 🔗 Future Expansions
- **Factions & Reputation System** for world interaction.
- **Guild Management & Custom Quests.**
- **In-game events & seasonal rewards.**

📌 **For schema updates, refer to [[GitHub Issues](https://github.com/yourusername/mythic-codex/issues)](https://github.com/yourusername/mythic-codex/issues).**