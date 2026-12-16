# <img src="https://cdn.simpleicons.org/linux/57CC99" width="34" height="34" alt="Green Linux penguin" /> About Me

I'm **Enrique Mezarina Rodriguez**, a Computer Science student at **George Mason University**.

I'm also studying **Mathematics** as a minor. I build local AI tools for things I do every day, like practicing code, finding music and searching my notes. My favorite part is testing where they break. Can a model spot a bug without running the code? Does the best music recommender still win when the catalog changes?

## 🐸 Projects

**[AM — Code Analysis & Automated Testing](https://github.com/Ejozef13/AM)** — I turn study notes into debugging exercises for Python, Java, C and C++. Python’s AST module and Tree-sitter inspect the code structure, while restricted Docker containers run submissions against reference solutions. In a [comparison of four methods](https://github.com/Ejozef13/AM/blob/main/benchmarks/results.md) on 20 synthetic Python programs, static rules caught **7 of 15 faults**. Adding the local model alone caught no more. Running the code brought that to **11 of 15**, with no false alarms on the five correct programs.

**[April — Local AI Agent & Voice Companion](https://github.com/Ejozef13/April)** — April started as a talking Jack Russell terrier. Now she can search approved documents, cite sources and ask for help when the evidence is thin. I combined BM25 keyword search and LSA vectors using reciprocal rank fusion. On [160 held-out SQuAD questions](https://github.com/Ejozef13/April/blob/main/reports/squad-fa74899336b4/summary.md), hybrid search found the right paragraph in the top five **89.38%** of the time versus **87.50%** for SQLite FTS5. My [fictional insurance demo](https://github.com/Ejozef13/April/blob/main/reports/engineering.md) shows how April compares policy exclusions and extracts claims details for a human reviewer.

**[Audino — Music Recommendation & Analytics](https://github.com/Ejozef13/Audino)** — I tested six ways to recommend music, separating new discoveries from repeat plays. On the 20-artist ListenBrainz sample, user-based KNN beat popularity by **61.6% in discovery NDCG@10** for 71 eligible listeners. Artist affinity won on the wider sample of 210,414 plays. I serve all six models locally through FastAPI and track versions in a model registry. [See the rankings and API tests](https://github.com/Ejozef13/Audino/blob/main/docs/results/index.md).

**[Auto-Maintenance — Multi-Car Service Tracker](https://github.com/Ejozef13/Auto-Maintenance)** — A Python/Tkinter desktop app with vehicle-specific service records, searchable history, and CSV export. Separates storage from the interface and includes input validation, integer-cent costs, backups, temporary-file replacement, and legacy-data migration.

## 🏡 Homelab

My **[self-hosted homelab](https://github.com/Ejozef13/server)** is where I explore Linux, virtualization, storage, and networking by running services I actually use.

- **Compute & storage:** Three Proxmox virtual machines on a 16 GB host, TrueNAS/ZFS, and authenticated SMB shares.
- **Self-hosted services:** Debian and Docker Compose running Jellyfin and Navidrome, with persistent storage. I verified both services came back after a VM reboot.
- **Networking:** A dedicated WireGuard VM with nftables forwarding rules; I tested encrypted connections from Windows and an iPhone on my local network.
- **Local AI & monitoring:** Additional experience with Ollama, Open WebUI, Qdrant, AMD ROCm, Prometheus, and Grafana.

## 🌱 Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge) ![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge) ![Fish](https://img.shields.io/badge/Fish-34C534?style=for-the-badge&logo=fishshell&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**AI Agents & Speech**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-526D82?style=for-the-badge) ![Tool Routing](https://img.shields.io/badge/Tool%20Routing-526D82?style=for-the-badge) ![Assistant Memory](https://img.shields.io/badge/Assistant%20Memory-526D82?style=for-the-badge) ![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge) ![Piper TTS](https://img.shields.io/badge/Piper%20TTS-386FA4?style=for-the-badge) ![Vosk](https://img.shields.io/badge/Vosk-388E3C?style=for-the-badge) ![SearXNG](https://img.shields.io/badge/SearXNG-3050FF?style=for-the-badge&logo=searxng&logoColor=white) ![Open WebUI](https://img.shields.io/badge/Open%20WebUI-222222?style=for-the-badge) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-242424?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-185B55?style=for-the-badge&logo=langgraph&logoColor=white)

**Machine Learning**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Implicit ALS](https://img.shields.io/badge/Implicit%20ALS-526D82?style=for-the-badge) ![Matrix Factorization](https://img.shields.io/badge/Matrix%20Factorization-526D82?style=for-the-badge) ![Recommendation Systems](https://img.shields.io/badge/Recommendation%20Systems-526D82?style=for-the-badge) ![Chronological Evaluation](https://img.shields.io/badge/Chronological%20Evaluation-526D82?style=for-the-badge) ![Recall@K](https://img.shields.io/badge/Recall%40K-526D82?style=for-the-badge) ![NDCG@K](https://img.shields.io/badge/NDCG%40K-526D82?style=for-the-badge) ![DuckDB](https://img.shields.io/badge/DuckDB-383838?style=for-the-badge&logo=duckdb&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-075A9C?style=for-the-badge&logo=scipy&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

**APIs, Apps & Data**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![WebSockets](https://img.shields.io/badge/WebSockets-333333?style=for-the-badge) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![FTS5 Search](https://img.shields.io/badge/FTS5%20Search-003B57?style=for-the-badge) ![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?style=for-the-badge) ![PySide6 / Qt](https://img.shields.io/badge/PySide6%20%2F%20Qt-41CD52?style=for-the-badge&logo=qt&logoColor=black) ![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white) ![CSV](https://img.shields.io/badge/CSV-217346?style=for-the-badge) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

**Development & Testing**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![unittest](https://img.shields.io/badge/unittest-3776AB?style=for-the-badge) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge) ![Regression Testing](https://img.shields.io/badge/Regression%20Testing-526D82?style=for-the-badge) ![Neovim](https://img.shields.io/badge/Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white) ![tmux](https://img.shields.io/badge/tmux-1BB91F?style=for-the-badge&logo=tmux&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-34285E?style=for-the-badge&logo=ruff&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-1673A5?style=for-the-badge&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Systems & Homelab**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![AMD ROCm](https://img.shields.io/badge/AMD%20ROCm-ED1C24?style=for-the-badge&logo=amd&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white) ![TrueNAS](https://img.shields.io/badge/TrueNAS-0095D5?style=for-the-badge&logo=truenas&logoColor=white) ![ZFS](https://img.shields.io/badge/ZFS-2A667F?style=for-the-badge&logo=openzfs&logoColor=white) ![SMB](https://img.shields.io/badge/SMB-0078D4?style=for-the-badge) ![systemd](https://img.shields.io/badge/systemd-000000?style=for-the-badge&logo=systemd&logoColor=white) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white) ![nftables](https://img.shields.io/badge/nftables-333333?style=for-the-badge) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white) ![Jellyfin](https://img.shields.io/badge/Jellyfin-6341A5?style=for-the-badge&logo=jellyfin&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)

## 🌲 Connect

[![GitHub](https://img.shields.io/badge/GitHub-Ejozef13-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ejozef13)
[![Resume PDF](https://img.shields.io/badge/Resume-PDF-2D6A4F?style=for-the-badge)](resume/Enrique_Mezarina_Resume.pdf)
[![Resume Word](https://img.shields.io/badge/Resume-Word-1B4332?style=for-the-badge)](resume/Enrique_Mezarina_Resume.docx)

Outside of code, I work in parks and recreation, including facility operations, water park supervision, and teaching lifeguard rescue and emergency-response skills.
