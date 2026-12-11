<img src="assets/header.svg" width="100%" alt="Surendra. Member of Technical Staff at Parsewave. I turn ideas from papers into systems that can be deployed and used.">

<p align="center">
  <a href="https://www.linkedin.com/in/sai-surendra-ai/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-sai--surendra--ai-4f46e5?style=for-the-badge&labelColor=1e1b4b"></a>
  <a href="https://x.com/initlayers"><img alt="X" src="https://img.shields.io/badge/X-@initlayers-4f46e5?style=for-the-badge&logo=x&logoColor=white&labelColor=1e1b4b"></a>
  <a href="https://arxiv.org/abs/2611.32946"><img alt="ShellBench on arXiv" src="https://img.shields.io/badge/arXiv-2611.32946-4f46e5?style=for-the-badge&logo=arxiv&logoColor=white&labelColor=1e1b4b"></a>
  <a href="mailto:saisurendra.patthigulla@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-say%20hi-4f46e5?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1e1b4b"></a>
</p>

I work at Parsewave, where I test AI agents and check the graders that score them. I also build retrieval systems and Python backends, from the data pipeline to deployment.

## Things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Surendra-4/vectorflow-rag"><img src="assets/card-vectorflow.svg" width="100%" alt="Points in a vector space. A query point links to its nearest neighbours."></a>
      <h3><a href="https://github.com/Surendra-4/vectorflow-rag">VectorFlow-RAG</a></h3>
      <p>A RAG platform I built on my own, from the UI to the database. Search mixes BM25 with dense vectors and merges them with Reciprocal Rank Fusion. A cross-encoder then reranks the results. ChromaDB and FAISS sit behind one interface.</p>
      <p>FastAPI backend, Next.js front end, 1,000+ automated tests. In my FAISS benchmarks, HNSW served 100k vectors at p95 0.14 ms.</p>
      <p><a href="https://github.com/Surendra-4/vectorflow-rag"><b>Code</b></a> &nbsp;·&nbsp; <a href="https://vectorflow-rag.vercel.app"><b>Live demo</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Surendra-4/veripura-system"><img src="assets/card-veripura.svg" width="100%" alt="A chain of linked records. Each one is checked in turn."></a>
      <h3><a href="https://github.com/Surendra-4/veripura-system">VeriPura</a></h3>
      <p>A document-verification platform for food supply-chain compliance. It reads PDFs, images and CSVs with OCR and scores each document for fraud risk. Every check goes into a tamper-evident, hash-chained record that anyone can look up.</p>
      <p>FastAPI, PostgreSQL, JWT and Google OAuth2 login, Docker and NGINX on a cloud VM.</p>
      <p><a href="https://github.com/Surendra-4/veripura-system"><b>Code</b></a> &nbsp;·&nbsp; <a href="https://veripura-system.vercel.app"><b>Live demo</b></a></p>
    </td>
  </tr>
</table>

## AI evaluation at Parsewave

Parsewave is a training-data and evaluation lab for frontier AI. My work there:

- **ShellBench** ([arXiv:2611.32946](https://arxiv.org/abs/2611.32946)). I am a co-author. It has 100 agent tasks in Docker environments, run on 12 LLMs across 5 agent harnesses. That is 53,100 rollouts in total.
- **AutomationBench Verified.** I audited Zapier's AutomationBench, 600 business-workflow agent tasks. 206 of them had serious flaws in their checks. All were repaired and released.
- **LLM-judge grading pipeline.** I hardened the pipeline that scores model-graded tasks. It runs under a 511-test suite in CI.

## Research

- **IIT Goa.** Image restoration. I reproduced DnCNN, DRUNet and Restormer in PyTorch to their published scores. Then I designed a small feature-fusion step that adds +0.53 dB PSNR at almost no extra compute.
- **IIIT Hyderabad, LTRC.** A medical information-extraction pipeline that uses OCR and vision-language models to turn clinical documents into structured records.
- **NIT Rourkela.** Fatigue detection from speech and thermal video.

## Tools I use

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-1e1b4b?style=flat-square&logo=python&logoColor=a5f3fc">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-1e1b4b?style=flat-square&logo=pytorch&logoColor=a5f3fc">
  <img alt="Transformers" src="https://img.shields.io/badge/Transformers-1e1b4b?style=flat-square&logo=huggingface&logoColor=a5f3fc">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-1e1b4b?style=flat-square&logo=fastapi&logoColor=a5f3fc">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1e1b4b?style=flat-square&logo=langchain&logoColor=a5f3fc">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1e1b4b?style=flat-square&logo=langgraph&logoColor=a5f3fc">
  <img alt="FAISS" src="https://img.shields.io/badge/FAISS-1e1b4b?style=flat-square">
  <img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-1e1b4b?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1e1b4b?style=flat-square&logo=postgresql&logoColor=a5f3fc">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-1e1b4b?style=flat-square&logo=docker&logoColor=a5f3fc">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-1e1b4b?style=flat-square&logo=githubactions&logoColor=a5f3fc">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1e1b4b?style=flat-square&logo=typescript&logoColor=a5f3fc">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-1e1b4b?style=flat-square&logo=nextdotjs&logoColor=a5f3fc">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-1e1b4b?style=flat-square&logo=opencv&logoColor=a5f3fc">
</p>

## Say hi

I write about AI engineering on X as [@initlayers](https://x.com/initlayers), with 1.1M+ impressions so far.

If you want to talk about agent evals, benchmarks or retrieval, write to me at saisurendra.patthigulla@gmail.com.
