### Hi, I'm Oladimeji

I'm a final-year Computer Science student at the Federal University of Technology, Akure, in Nigeria, and an ML engineer. My research asks how to tell when a model has stopped being trustworthy where it's actually used: on patients unlike the training data, on cheap hardware, and on real photos rather than curated benchmarks.

**Research**

- **Compression and fairness in melanoma classification.** *Beyond Overall Performance: A Multi-Seed Audit of Compression-Induced Performance and Fairness Shifts in Melanoma Classification*, with Timothy Ayelagbe. Accepted at TAIMMA 2027 (Springer CCIS). Code and results: [compression-subgroup](https://github.com/oladimeji-balogun/compression-subgroup) · [DOI 10.5281/zenodo.25184968](https://doi.org/10.5281/zenodo.25184968). Several conclusions that looked solid with one training seed didn't hold across seeds, which became one of the findings.
- **Offline tomato disease diagnosis.** With Prof. O. O. Obe, presented at the SOCTHADICK Conference in 2026. A bilingual (English/Yoruba) phone app that runs a 2.77 MB quantised model with no internet: [tomatoai-app](https://github.com/oladimeji-balogun/tomatoai-app), training pipeline in [tomatoai](https://github.com/oladimeji-balogun/tomatoai). It was evaluated on lab images; when I tried it on real field photos it didn't hold up, so the app now warns users while I collect field data to retrain it.
- **LightCXR** ([pneumonia-xai](https://github.com/oladimeji-balogun/pneumonia-xai)): a 270K-parameter CNN I designed for pneumonia screening on a plain CPU, about 8× faster than MobileNetV2 for 0.015 lower AUC. Grad-CAM showed one correct prediction driven by the shoulder rather than the lungs.
- I lead the Computer Vision and Autonomous Systems focus group at [ML Collective](https://mlcollective.org), working on reliability-aware compression for driving perception.

**Things I've built**

- [voice-desk](https://github.com/oladimeji-balogun/voice-desk): a voice support agent for an online store. You talk to it in the browser about orders and returns and it talks back, grounded in real order data and store policy. LiveKit, Deepgram, Cartesia, OpenAI, FastAPI, pgvector.
- [labari](https://github.com/oladimeji-balogun/labari): one sub-1B model for news topic classification and headline generation in Hausa, Igbo, Nigerian Pidgin and Yoruba. 4th of 83 teams at the DSN Bootcamp Hackathon 2026.
- [shopdesk-support](https://github.com/oladimeji-balogun/shopdesk-support): a text support agent that decides whether a question needs the knowledge base (RAG), a database lookup (tool call) or a human, then handles it. LangChain, Groq, Pinecone, FastAPI.
- [photon](https://github.com/oladimeji-balogun/photon-backend): an LLM agent system that writes reviews in a specific Yelp user's voice and recommends places for them. Built for the DSN x Bluechip LLM Agent Challenge. LangGraph, Groq, BM25.
- [agentic-doctor-appointment-system](https://github.com/oladimeji-balogun/agentic-doctor-appointment-system): a multi-agent assistant for booking and managing doctor appointments. [Live demo](https://agentic-doctor-appointment-system.vercel.app).
- [yoruba-instruct](https://github.com/oladimeji-balogun/yoruba-instruct) (in progress): 4,773 Alpaca instructions machine-translated into Yoruba with NLLB-200, as training data for fine-tuning Qwen 2.5-3B.

I also write C++ when I want to slow down and understand things properly, e.g. [savant](https://github.com/oladimeji-balogun/savant) and [banksy](https://github.com/oladimeji-balogun/banksy).

**Tools I reach for:** Python, PyTorch, Hugging Face, LangGraph/LangChain, FastAPI, Postgres/pgvector, Docker, LiveKit. Some React, C++ and Go.

**Find me:** [oladimejibalogun.com](https://oladimejibalogun.com) · [ORCID](https://orcid.org/0009-0002-9321-478X) · [LinkedIn](https://www.linkedin.com/in/oladimeji-balogun/) · [X](https://x.com/dimeji_ai) · [oladimejibee.me@gmail.com](mailto:oladimejibee.me@gmail.com)
