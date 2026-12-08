# Tower of Habits: Citadel of Ascension

**Tower of Habits** (`tower-of-habits`) is a self-hosted, retro pixel-art RPG productivity and wellness platform. Engineered with a **100% positive-reinforcement philosophy**, it flips the punitive Habitica model on its head: users climb an infinite, procedurally generated Ascension Tower by logging productive real-life actions with **zero HP loss or penalty for taking rest days**.

---

## 1. System Architecture & Component Hierarchy

```mermaid
graph TD
    subgraph ClientLayer["Frontend & Client Endpoints"]
        PWA["Web Browser & Android/iOS PWA (Port 3000)"]
        Capacitor["Capacitor Native Mobile Wrapper"]
    end

    subgraph ServerCore["Node.js Express Application Server"]
        Express["Express API Gateway (:3000)"]
        
        subgraph RouteModules["Modular Subsystems"]
            R_Player["/api/player (XP, Level, Class, Equipment)"]
            R_Activities["/api/activities (Reverse-Task Logging)"]
            R_Workouts["/api/workouts (Equipment-Aware Dungeon)"]
            R_Fridge["/api/fridge (Grocy ERP & Mealie Sync)"]
            R_Health["/api/health (Sleep & Stress Recovery)"]
            R_Tower["/api/tower (Infinite PRNG Floor Engine)"]
            R_Boss["/api/boss (Monthly World Titan Raids)"]
            R_Rewards["/api/rewards (Guilt-Free Life Shop)"]
        end

        DB["Citadel DB Engine (data/citadel_db.json)"]
    end

    subgraph ExternalServices["Homelab & Third-Party Integrations"]
        Grocy["Grocy ERP Hub (:9283 /api)"]
        Mealie["Mealie Recipe Webhooks"]
        HealthBridge["Apple Health / Google Health Connect"]
    end

    PWA & Capacitor --> Express
    Express --> RouteModules
    RouteModules --> DB
    R_Fridge <-->|REST API Ingestion & Stock Decrement| Grocy
    R_Fridge <--|Recipe Sync| Mealie
    R_Health <--|Sleep & Stress Metrics| HealthBridge
```

---

## 2. Core Pillars & Mechanics

### 1. Reverse-Task Model ("Log What You Did")
Traditional habit trackers present an overwhelming list of uncompleted tasks that punish the user with red marks and damage. Tower of Habits turns this into an accomplishment log:
- Doing dishes, taking a walk, cooking a clean meal, or reading documentation awards instant XP and gold.
- Daily resting simply pauses your climb; your character never suffers damage or level downgrades.

### 2. Equipment-Aware Workout Dungeon
The workout subsystem adapts to whatever physical equipment is available in the user's home gym:
- **Balance Board / Wobble Board**: Special balance push-ups, single-leg stabilization drills, and rocker squats.
- **Strength Gear**: Dumbbells, kettlebells, pull-up bar, resistance bands, workout bench.
- **Mobility**: Foam roller, yoga mat, calisthenics bodyweight routines.

### 3. Smart Kitchen & Grocy ERP Integration
The built-in fridge tracker synchronizes with self-hosted **Grocy** instances:
- Ingests real-time inventory from `http://your-grocy:9283/api`.
- When the user logs eating a meal in Tower of Habits, the application can automatically decrement the corresponding food stock in Grocy via webhook.
- High-nutrition foods (protein, leafy greens, water) grant active RPG status buffs (*Muscle Fuel Surge*, *Hydrated Clarity*).

### 4. Deterministic Infinite Floor Generator
The Ascension Tower features seeded pseudo-random floor generation:
- **Floors 1–50**: Hand-crafted tribute floors (Minecraft Voxel World, Helldivers 2 Malevelon Creek, CS2 Bomb Site B, Bitcoin Halving Spire, Cyberpunk Neo-Tower 2077).
- **Floors 51–10,000+**: Synchronized deterministic generation ensuring all players in the community encounter identical floor themes, challenges, and enemy bosses.

---

## 3. API Route Catalog

| Endpoint | Method | Functionality |
| :--- | :--- | :--- |
| `/api/player` | `GET`, `POST` | Fetches character state, level, stats (STR, INT, CON, PER), inventory |
| `/api/activities` | `POST` | Logs a completed task/activity and calculates earned XP and gold |
| `/api/workouts` | `GET`, `POST` | Filters routines by user equipment and records completed workout sets |
| `/api/fridge` | `GET`, `POST` | Ingests pantry items, queries Grocy inventory, and consumes meal items |
| `/api/health` | `POST` | Logs hours of sleep and stress rating (1–5) to grant wellness buffs |
| `/api/tower` | `GET` | Returns current floor layout, boss requirements, and climb progress |
| `/api/boss` | `POST` | Submits damage to the current monthly world boss raid |
| `/api/rewards` | `GET`, `POST` | Buys pixel equipment or real-life reward vouchers |

---

## 4. Self-Hosting & Deployment

### Docker Compose Configuration

```yaml
version: '3.8'
services:
  tower-of-habits:
    build: .
    container_name: tower-of-habits
    ports:
      - "3000:3000"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - PORT=3000
      - GROCY_API_URL=http://192.168.0.2:9283/api
      - GROCY_API_KEY=your_grocy_token
```
