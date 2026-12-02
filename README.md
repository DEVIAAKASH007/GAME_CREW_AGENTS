# 🎮 AI-Powered Game Development System using CrewAI

An AI-powered multi-agent game development system that aims to automate 2D game creation using specialized AI agents. The system uses CrewAI and Google Gemini to transform game ideas into designs, generate Python game code, and review the implementation.

## 🚀 Project Overview

Developing a game traditionally requires multiple stages, including game design, coding, testing, and debugging. This project explores how multiple AI agents can collaborate to automate these stages.

The system defines three specialized AI agents that work together:

1. **Game Designer Agent** – Converts user ideas into detailed game designs.
2. **Python Game Developer Agent** – Generates game code using Pygame.
3. **QA Engineer Agent** – Reviews the generated code and suggests improvements.

## 🤖 AI Agents

### 1. Creative Game Designer
- Understands the user's game idea.
- Defines game objectives, rules, and mechanics.
- Identifies players, enemies, and interactive objects.
- Creates a structured Game Design Document.

### 2. Senior Python Game Developer
- Converts the game design into Python code.
- Implements game loops, event handling, and rendering.
- Uses Pygame to develop 2D game mechanics.
- Generates standalone Python game scripts.

### 3. QA Engineer & Code Reviewer
- Reviews generated Python code.
- Checks syntax and potential runtime errors.
- Verifies implementation against the game design.
- Suggests improvements and generates revised code.

## 🏗️ System Architecture

```text
           User Game Idea
                 |
                 v
       Creative Game Designer
                 |
                 v
        Game Design Document
                 |
                 v
      Python Game Developer
                 |
                 v
          Pygame Code
                 |
                 v
       QA Engineer Agent
                 |
                 v
       Reviewed Game Code
                 |
                 v
         Pygbag Build
                 |
                 v
       Browser Deployment
            (Ngrok)
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| CrewAI | Multi-agent orchestration framework |
| Google Gemini 2.5 Flash | Large Language Model |
| Pygame | 2D game development |
| Serper API | Web search tool |
| Pygbag | Browser-based Pygame deployment |
| Pyngrok | Public URL tunneling |
| Google Colab | Development environment |

## ⚙️ Setup and Installation

### 1. Clone the Repository

```bash
git clone https://github.com/DEVIAAKASH007/game-crew.git
cd game-crew
```

### 2. Install Dependencies

```bash
pip install -U crewai
pip install "crewai[google-genai]"
pip install "crewai[tools]"
pip install pygame pygbag pyngrok
```

### 3. Configure API Keys

The notebook uses Google Colab Secrets to store API keys.

Configure the following secrets:

- `gemini` – Google Gemini API key.
- `serper` – Serper API key.
- Ngrok authentication token – Required for public tunneling.

Never expose API keys directly in your source code.

### 4. Run the Notebook

Open the Jupyter Notebook in Google Colab and execute the cells.

**Notebook:** `game_crew_sec3.ipynb`

## 🌐 Browser Deployment

The notebook includes a deployment workflow using Pygbag and Ngrok.

1. Generate the Python game code.
2. Save the game as `main.py`.
3. Build the game using Pygbag.
4. Start a local HTTP server.
5. Create a public URL using Ngrok.
6. Access the game through the generated URL.

## 📂 Project Structure

```text
AI-Game-Development/
│
├── game_crew_sec3.ipynb
├── main.py
├── requirements.txt
└── README.md
```

## 🎯 Key Concepts Demonstrated

- Multi-Agent AI Systems
- Agent Roles, Goals and Backstories
- LLM Integration
- AI-Assisted Code Generation
- Automated Code Review
- Python Game Development
- Browser-Based Deployment

## 🔮 Future Enhancements

- Implement complete CrewAI task and crew orchestration.
- Accept custom game ideas dynamically from users.
- Automate game code generation and execution.
- Add automated runtime testing and debugging.
- Support multiple game genres and difficulty levels.
- Provide an interactive web interface for game generation.

## 👨‍💻 Author

**Aakash Kondapalli**

B.Tech – Artificial Intelligence

GitHub: [DEVIAAKASH007](https://github.com/DEVIAAKASH007)

---

⭐ If you find this project interesting, consider giving it a star!