# Sentiment Analysis Model Serving

## Overview
This repository is a structured experimentation platform for studying machine learning model serving architectures.

The goal is not merely to expose a sentiment analysis model via an API, but to systematically evaluate and compare multiple serving approaches across different abstraction levels:

- Custom FastAPI + Docker (baseline)
- Ray Serve
- BentoML
- AWS SageMaker
- Kubernetes (EKS)
- CPU vs GPU execution

This project focuses on production-grade inference systems, performance engineering, and architectural trade-offs.