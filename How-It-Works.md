
---

## **How-It-Works.md**
```markdown
# How It Works

The application is built with **Java Swing** and organized into several classes:

### 🧩 Core Classes
- **App.java** – Main UI controller and event handling
- **CharacterSheet.java** – Holds the current character's data
- **AbilityScores.java** – Stores ability scores and calculates modifiers
- **CharacterCalc.java** – Static methods for computing bonuses, AC, and speed
- **CharacterIO.java** – JSON export and pretty-print formatting
- **Data.java** – Loads race, class, and equipment data

---

### ⚙️ Key UI Panels
- **Basics Tab** – Name, race, class, alignment, and background
- **Abilities Tab** – View and edit ability scores
- **Equipment Tab** – Choose equipment based on class proficiencies
- **Summary Tab** – Final character overview

---

### 🧮 How Bonuses Are Applied
1. **Base Scores** are set manually or via a generator.
2. **Racial Bonuses** are applied when a race is chosen.
3. **Modifiers** are recalculated in real-time.
