# 🌾 AgriRAG AI

An AI-powered agriculture assistant that combines Retrieval-Augmented Generation (RAG), structured agricultural datasets, analytics, and LLM-based explanations to provide evidence-based answers to agriculture-related questions.

## 📌 Project Overview

AgriRAG AI is designed as an intelligent agriculture assistant that allows users to ask questions about crops, states, production, weather, soil, trends, rankings, and agricultural datasets.

Instead of allowing the LLM to calculate values on its own, the application first processes the query using a structured query engine, retrieves the relevant evidence, calculates the required result, and then uses the LLM to explain the verified result.

This approach helps provide more reliable and transparent answers.

## ✨ Key Features

- 🤖 AI-powered agriculture assistant
- 🔎 Evidence-based question answering
- 📊 Agriculture analytics and visualizations
- 🌱 Crop and production analysis
- 🗺️ State-level agriculture information
- 🌦️ Weather and climate information from available datasets
- 🧪 Soil intelligence and soil data analysis
- 📈 Trend analysis
- 🏆 Top-N and bottom-N rankings
- ⚖️ State and crop comparisons
- 💬 Chat memory for follow-up questions
- 📋 Query history
- 📚 Dataset explorer
- 🎯 Confidence levels for answers
- 📊 Automatically generated charts
- 🧠 LLM used for explanation rather than numerical calculation
- 🚫 Out-of-domain query handling
- 🎮 Demo mode for showcasing the system

## 🧠 How It Works

The application follows a structured query-processing pipeline:

1. User asks an agriculture-related question.
2. The query is classified according to its type.
3. Relevant agricultural data is identified.
4. The application filters, groups, sorts, and calculates the required information.
5. Evidence and calculated results are generated.
6. A confidence level is assigned based on the available evidence.
7. The LLM explains the already-computed result.
8. The application presents the answer along with evidence and visualizations.

### Important Design Principle

The LLM does not perform the core numerical calculations.

The structured query engine calculates the result first, and the LLM is used to explain the verified result. This helps reduce the risk of incorrect calculations or unsupported answers.

## 📊 Dataset

The application uses **7 agricultural datasets** containing approximately:

- **895,174 raw records**
- Approximately **5,700 aggregate records**

The datasets are used for agriculture, crop, state, soil, and weather-related analysis.

## 🔍 Supported Query Types

The system supports several types of questions, including:

- Exact lookups
- Total and average calculations
- Top-N rankings
- Bottom-N rankings
- State comparisons
- Crop comparisons
- Year-over-year trends
- Weather queries
- Soil queries
- General agriculture questions
- Out-of-domain questions

## 📈 Visualizations

The application can automatically generate charts for supported queries, including:

- Bar charts for rankings and comparisons
- Line charts for trends over time

## 🖥️ Application Pages

The dashboard includes:

- AI Assistant
- Agriculture Analytics
- Weather & Climate
- Soil Intelligence
- Dataset Explorer
- Query History
- System Information

## 🛠️ Technologies Used

- React
- JavaScript
- JSX
- LLM / Generative AI
- RAG concepts
- Structured data processing
- Recharts
- Modern web UI technologies

## 📸 Screenshots

Screenshots demonstrating the AgriRAG AI application will be added here.

## 🏆 Hackathon Project

AgriRAG AI was developed as a hackathon project focused on applying AI, RAG concepts, structured agricultural data, and modern web technologies to agriculture-related problem solving.

## ⚠️ Current Limitations

- The available historical weather data currently extends only to 2020.
- Some year-level queries are available only for major crops and states.
- District-level questions are currently represented through state-level aggregates.
- Chat memory and query history are maintained during the current application session.

## 🚀 Future Scope

Possible future improvements include:

- Live weather and climate APIs
- Real-time agricultural data
- District-level analytics
- More crop datasets
- Multilingual agriculture assistance
- Voice-based agricultural queries
- Integration with government agriculture services
- Farmer-focused mobile application
- Real-time market price information
- More advanced RAG retrieval
- Cloud-based data storage and deployment

## 📚 Purpose

The goal of AgriRAG AI is to demonstrate how AI and structured agricultural data can be combined to build a reliable, explainable, and interactive agriculture assistant.
