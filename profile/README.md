<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a5f&height=220&section=header&text=CoinSense%20AI&fontSize=62&fontColor=ffffff&fontAlignY=38&desc=Autonomous%20Multi-Agent%20Trading%20Research&descSize=20&descAlignY=60&descColor=ffffff" width="100%"/>

### An autonomous multi-agent system for Solana meme-coin trading, built around decision-making and risk management.

Final project · B.Sc. Computer Science, AI Engineering track · The Academic College of Management (Colman)

</div>

> [!IMPORTANT]
> **Simulation only.** CoinSense AI runs in backtesting and paper trading. It never signs or sends a transaction with real funds. This is a research project, not financial advice.

## How it works

Every trading cycle is one run of a LangGraph graph. The agents share a single state and never call each other directly.

```mermaid
flowchart LR
    D[Data Agent] --> R[Risk Agent] --> S[Strategy Agent] --> V[Supervisor] --> E[Execution Agent]
    classDef agent fill:#0f172a,stroke:#1e3a5f,color:#ffffff,stroke-width:2px;
    class D,R,S,V,E agent;
```

| Agent | Role |
| --- | --- |
| **Data** | Collects market, on-chain and social data and builds a feature snapshot per token |
| **Risk** | Scores each token from 0 to 100 and flags scam indicators |
| **Strategy** | Decides BUY, SELL or HOLD with confidence, position size and a rationale |
| **Supervisor** | Approves, resizes or rejects each decision against risk limits, and can halt the session |
| **Execution** | Fills approved orders in a paper-trading ledger using live Jupiter quotes |

## Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-1e3a5f?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1e3a5f?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-1e3a5f?style=for-the-badge&logo=openai&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1e3a5f?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e3a5f?style=for-the-badge&logo=postgresql&logoColor=white)
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-1e3a5f?style=for-the-badge&logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1e3a5f?style=for-the-badge&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-1e3a5f?style=for-the-badge&logo=huggingface&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-1e3a5f?style=for-the-badge&logo=mlflow&logoColor=white)
![React](https://img.shields.io/badge/React-1e3a5f?style=for-the-badge&logo=react&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-1e3a5f?style=for-the-badge&logo=solana&logoColor=white)

</div>

## Team

| Member | Focus |
| --- | --- |
| **Lior Vaynes** | Data Agent: collectors, normalization, features, historical datasets |
| **Ofek Ellenbogen** | Risk Agent: rule checks, scam classifier, risk score |
| **Shir Hahn** | Strategy Agent: signal models, sentiment fine-tuning, LLM reasoner, exit logic |
| **Noa Ben Yehonatan** | Execution Agent, paper-trading engine, React dashboard |
| **Bar Engel** | Supervisor, LangGraph orchestration, FastAPI server, PostgreSQL schema |

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a5f,100:0f172a&height=110&section=footer" width="100%"/>

</div>
