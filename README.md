# Pokémon League

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=1f1f1f)
![D3.js](https://img.shields.io/badge/D3.js-F9A03C?style=for-the-badge&logo=d3&logoColor=white)

**An interactive data visualization of a fictional Pokémon League.**

This project was developed as a web-based visualization for the _Web-based Data Visualisation_ course at Malmö University during the spring semester of 2026.

Explore the league by selecting a generation, opening a gym, and comparing participant results. Each Pokémon also has a detail view with score history, placements, and trends.

**[Open the live version on GitHub Pages](https://siggebrandt.github.io/PokemonLeague/)**

## Features

- Filter the league and participants by generation
- Choose from five different gyms
- View final scores and placements in a scoreboard
- Compare the number of competitions with total scores in a scatter plot
- Explore weighted gym skills in a radar chart
- View a Pokémon's top score, total score, and best placement
- Follow score development over time in a line chart and table
- Use themed backgrounds and a custom Pokémon pixel font

## How It Works

The page is built as a simple **single-page application** using vanilla JavaScript. `index.html` contains the three main views, while CSS controls which view is visible.

```mermaid
flowchart TD
    A[User opens index.html] --> B[D3.js is loaded]
    B --> C[dataset.js loads static league data]
    C --> D[startPage.js builds the start page]
    D --> E{User selection}

    E -->|Selects generation| F[Filter Pokémon and gym results]
    E -->|Opens gym| G[gymPage.js calculates results]
    E -->|Opens Pokémon| H[index.js builds the Pokémon detail view]

    F --> D
    G --> I[Radar chart + scatter plot + scoreboard]
    H --> J[Line chart + statistics + results table]
```

### User Flow

```mermaid
sequenceDiagram
    actor User
    participant Start as Start Page
    participant Dataset
    participant Gym as Gym View
    participant Pokemon as Pokémon View

    User->>Start: Select generation
    Start->>Dataset: Read season.coaches and competitionDays
    Dataset-->>Start: Return participants and results
    Start-->>User: Show Pokémon and gym cards

    User->>Gym: Open a gym
    Gym->>Dataset: Aggregate scores by discipline
    Dataset-->>Gym: Return participants and scores
    Gym-->>User: Show radar chart, scatter plot, and scoreboard

    User->>Pokemon: Open a Pokémon
    Pokemon->>Dataset: Filter all results by participant ID
    Dataset-->>Pokemon: Return score history and placements
    Pokemon-->>User: Show line chart and detail table
```

### Data Model

```mermaid
erDiagram
    SEASON ||--o{ COACH_LINK : contains
    SEASON ||--o{ TRAINER_LINK : assigns
    SEASON ||--o{ COMPETITION_DAY : schedules
    PARTICIPANT ||--o{ COACH_LINK : has
    COACH ||--o{ COACH_LINK : coaches
    PARTICIPANT ||--o{ TRAINER_LINK : is_trained_by
    TRAINER ||--o{ TRAINER_LINK : trains
    PARTICIPANT ||--o{ SCORE : achieves
    COMPETITION_DAY ||--o{ EVENT : includes
    EVENT ||--o{ SCORE : records
    DISCIPLINE ||--o{ EVENT : defines
    DISCIPLINE ||--o{ TRAINER : specializes

    SEASON {
        number year
        array coaches
        array competitionDays
        array trainers
    }
    PARTICIPANT {
        number id
        number dexNumber
        string pokemonName
        string type
        array colors
    }
    COACH_LINK {
        number participantId
        number coachId
    }
    TRAINER_LINK {
        number participantId
        number trainerId
    }
    DISCIPLINE {
        number id
        string gymName
        string color
        object skillFactors
    }
    EVENT {
        number disciplineId
        array scores
    }
    SCORE {
        number participantId
        number score
    }
    TRAINER {
        number id
        string name
        number disciplineId
    }
```

---

## Technology

| Technology         | Usage                                                                |
| ------------------ | -------------------------------------------------------------------- |
| HTML5              | Page structure and views                                             |
| CSS3               | Layout, theme design, and view switching                             |
| Vanilla JavaScript | Navigation, data filtering, calculations, and DOM rendering          |
| D3.js v7           | Scales, axes, lines, radar charts, scatter plots, and visualizations |
| GitHub Pages       | Static website hosting                                               |

D3.js and the dataset are delivered locally. Pokémon portraits are loaded through external URLs from [PMDCollab/SpriteCollab](https://github.com/PMDCollab/SpriteCollab), an open GitHub repository maintained by PMDCollab that hosts sprite and portrait assets. The project builds a portrait URL from each Pokémon's Pokédex number, so no portrait images are downloaded or stored in this repository.

---

## Project Structure

```text
.
├── index.html       # Views and script/stylesheet connections
├── index.js         # Pokémon detail view, radar chart, and statistics
├── startPage.js     # Generations, start page, and Pokémon cards
├── gymPage.js       # Gym view, scoreboard, and scatter plot
├── dataset.js       # League data, participants, competitions, and gyms
├── index.css        # Global styles and Pokémon page layout
├── startPage.css    # Start page and card layout
├── gymPage.css      # Gym view and chart layout
├── d3.v7.min.js     # Local D3 library copy
├── bilder/          # Background and gym images
├── icons/           # Navigation icons
└── fonts/           # Custom Pokémon pixel font
```

---

## Dataset

All application data is stored as JavaScript arrays and objects in [`dataset.js`](dataset.js). It is **static demo data**, not data from an API or database. The application loads it before the interface is rendered, then uses ID values to combine information from the different arrays.

`Pokémon` in this project represent participants in the league. Their names and metadata come from the static data in `dataset.js`; only the portrait images are loaded from an external source.

The dataset is divided into the following entities:

| Dataset        | Purpose                                          | Important fields                                   |
| -------------- | ------------------------------------------------ | -------------------------------------------------- |
| `participants` | Defines each Pokémon                             | `id`, `dexNumber`, `pokemonName`, `type`, `colors` |
| `seasons`      | Defines each generation and its competitions     | `year`, `coaches`, `trainers`, `competitionDays`   |
| `disciplines`  | Defines the gyms                                 | `id`, `gymName`, `color`, `skillFactors`           |
| `coaches`      | Defines the available coaches                    | `id`, `name`, `skillId`                            |
| `trainers`     | Defines the trainers associated with disciplines | `id`, `name`, `disciplineId`                       |
| `skills`       | Defines the five skill categories                | `id`, `name`, `fullName`                           |
| `locations`    | Defines available location identifiers           | `id`, `name`                                       |

### How the IDs are connected

The different arrays do not contain each other's full objects. They are connected through numeric IDs:

```text
participant.id
  └── season.coaches[].participantId
  └── season.trainers[].participantId
  └── event.scores[].participantId

discipline.id
  └── event.disciplineId
  └── trainer.disciplineId
  └── discipline.skillFactors

coach.id
  └── season.coaches[].coachId

trainer.id
  └── season.trainers[].trainerId
```

For example, a gym view follows this process:

1. A user selects a gym. Its `discipline.id` identifies that gym.
2. `gymPage.js` searches the selected season's `competitionDays`.
3. Each competition day contains events with a `disciplineId`.
4. Events belonging to the selected gym contain a `scores` array.
5. Each score connects a `participantId` to a numeric score.
6. `participants` is searched with that `participantId` to find the Pokémon's name and image.

For a Pokémon detail view, the process is reversed:

1. A Pokémon card contains the selected participant object.
2. The application filters every event in the selected season by `participant.id`.
3. Matching `score` objects are collected into a score history.
4. The application calculates the top score, total score, and placements.
5. D3.js converts that calculated data into a line chart and table.
