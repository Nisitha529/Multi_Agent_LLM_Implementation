# Doctor Appointment Agentic System

This project implements an AI-powered agentic system for managing doctor appointments using LangGraph. The system provides a conversational interface where users can check doctor availability, book appointments, cancel existing appointments, and reschedule visits through natural language queries. It features a supervisor agent that intelligently routes requests to specialized worker nodes for information retrieval or booking operations.

The system is built with FastAPI for the backend API and includes a Streamlit web interface for user interactions. It leverages structured tools for database operations and implements proper validation for dates and identification numbers. The agentic workflow ensures efficient handling of user queries while maintaining context throughout the conversation.
