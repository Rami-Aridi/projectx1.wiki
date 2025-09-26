# Welcome to the Project X1 wiki!
**Project X1** is a comprehensive setup project enabling developers, system administrators, and learners to install and operate an end-to-end AI stack. It combines Debian 12 Bookworm (the foundational OS), aaPanel (server management), Portainer CE (container orchestration), and a locally hosted LLM—all configured for seamless integration. This hands-on approach teaches critical skills in infrastructure management, containerization, and on-premise AI deployment without relying on cloud services.

---

_This guide walks you through setting up Debian 12 Bookworm (64-bit), managing servers via aaPanel Control Panel, orchestrating Docker containers with Portainer CE, and running an on-premise Large Language Model using Ollama Docker and its web interface._

**Detailed Breakdown:**

- Debian 12.12 Bookworm: _The base OS (64-bit) optimized for stability._
- aaPanel Control Panel:_ A user-friendly web interface for server, database, and service management._
- Portainer CE: _Designed for Docker image and container management—ideal for orchestrating the LLM stack._
- Ollama (Docker) + Web UI:
     * _Ollama is a popular open-source framework for hosting Large Language Models locally, supporting inference via CLI or web APIs._
     * _“AnythingLLM” refers to Ollama’s ability to run multiple models; here, it’s used as the model runner._
     * _Portainer CE integrates with Ollama containers for full control over image versions and configurations._