# 🏠 Net-Zero Energy Builder Model

An ML-driven **Net-Zero Energy Building (NZEB) decision-support project** for predicting building energy consumption, exploring design scenarios, and exposing model capabilities through an API-oriented architecture.

## 🎯 Objective

Building design involves trade-offs across energy consumption and multiple physical/design parameters. This project explores how machine learning can support early-stage decision making by predicting site energy use and comparing alternative configurations.

## 🔄 System Workflow

```text
Building / Design Inputs
          ↓
 Feature Preparation
          ↓
 Machine Learning Model
          ↓
 Energy Consumption Prediction
          ↓
 Scenario / Design Optimization
          ↓
 Recommended Configurations
          ↓
 Dashboard / FastAPI Integration
```

## 🧠 Machine Learning

The project uses supervised machine learning to model **Total Site Energy Consumption** from building-related input features. The repository also explores scenario-based design optimization so predictions can be used as decision-support signals rather than as a standalone model output.

If you are reviewing model performance, use the evaluation results produced by the repository's current experiments rather than treating a headline accuracy figure as universally representative of every scenario.

## ⚙️ Application Architecture

```text
                ┌─────────────────┐
                │ Building Inputs │
                └────────┬────────┘
                         ↓
                ┌─────────────────┐
                │  ML Prediction  │
                └────────┬────────┘
                         ↓
                ┌─────────────────┐
                │ Design Scenarios │
                └────────┬────────┘
                         ↓
                ┌─────────────────┐
                │ Decision Support│
                └────────┬────────┘
                         ↓
             ┌───────────┴───────────┐
             ↓                       ↓
       FastAPI / API            Dashboard UI
```

## 🧰 Technology Focus

- **Python** — data and ML workflow
- **Machine Learning** — energy prediction
- **FastAPI** — API-oriented model integration
- **Interactive dashboarding** — scenario exploration and results
- **Data preprocessing & feature engineering** — model input preparation

## 📌 Key Capabilities

- Predict Total Site Energy Consumption
- Evaluate alternative building/design scenarios
- Explore energy-efficient configurations
- Support API-based frontend integration
- Use ML as a decision-support layer for sustainable building design

## 🔬 Research Relevance

The project demonstrates how predictive modeling can be connected to an engineering optimization problem: **predict → compare scenarios → support a design decision**. This framing is useful for sustainable-building applications where the goal is not only prediction accuracy but also actionable design guidance.

## 🚀 Getting Started

The repository is organized around the project's existing ML/API implementation. Start by inspecting the available notebooks, Python modules, and application entry points, then install the dependencies specified by the project before running the corresponding workflow.

```bash
git clone https://github.com/JDjeneel/Net-Zero-Energy-Builder-Model.git
cd Net-Zero-Energy-Builder-Model
```

## 🔮 Future Improvements

- Add a reproducible training pipeline and experiment configuration
- Report MAE/RMSE/R² alongside classification-style metrics where appropriate
- Add model explainability for design recommendations
- Add scenario comparison and sensitivity analysis
- Containerize the API and dashboard
- Add automated tests for preprocessing and inference
- Add model/version tracking for repeatable experiments

## 📌 Project Status

**Machine-learning decision-support project.** The repository focuses on energy prediction, design exploration, and API-oriented integration for NZEB applications.

---

Built with **Python + Machine Learning + FastAPI** by **Jeneel Dangi**.