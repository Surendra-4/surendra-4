<img src="assets/plate-light.svg#gh-light-mode-only" width="100%" alt="Surendra, Member of Technical Staff at Parsewave. I turn ideas from papers into systems that can be deployed and used. A star chart of where I have worked from 2025 to 2026: NIT Rourkela, VeriPura, IIIT Hyderabad, IIT Goa and Parsewave, where I am now. A dotted line runs on to an open star marked with a question mark.">
<img src="assets/plate-dark.svg#gh-dark-mode-only" width="100%" alt="Surendra, Member of Technical Staff at Parsewave. I turn ideas from papers into systems that can be deployed and used. A star chart of where I have worked from 2025 to 2026: NIT Rourkela, VeriPura, IIIT Hyderabad, IIT Goa and Parsewave, where I am now. A dotted line runs on to an open star marked with a question mark.">

I work at Parsewave, where I test AI agents and check the graders that score them. I also build retrieval systems and Python backends, from the data pipeline to deployment.

[LinkedIn](https://www.linkedin.com/in/sai-surendra-ai/) &nbsp;·&nbsp; [X @initlayers](https://x.com/initlayers) &nbsp;·&nbsp; [ShellBench on arXiv](https://arxiv.org/abs/2611.32946) &nbsp;·&nbsp; [Email](mailto:saisurendra.patthigulla@gmail.com)

## Things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Surendra-4/rag-observatory#gh-light-mode-only"><img src="assets/rag-observatory-light.svg" width="100%" alt="A field of points with one gold query point joined to its four nearest neighbours."></a>
      <a href="https://github.com/Surendra-4/rag-observatory#gh-dark-mode-only"><img src="assets/rag-observatory-dark.svg" width="100%" alt="A field of points with one gold query point joined to its four nearest neighbours."></a>
      <h3><a href="https://github.com/Surendra-4/rag-observatory">The RAG Observatory</a></h3>
      <p>A RAG platform I built on my own, from the UI to the database.</p>
      <p><a href="https://github.com/Surendra-4/rag-observatory"><b>Code</b></a> &nbsp;·&nbsp; <a href="https://rag-observatory.vercel.app"><b>Live demo</b></a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Surendra-4/veripura-system#gh-light-mode-only"><img src="assets/veripura-light.svg" width="100%" alt="Five records joined in a chain. Each record carries the hash of the one before it. The newest is gold."></a>
      <a href="https://github.com/Surendra-4/veripura-system#gh-dark-mode-only"><img src="assets/veripura-dark.svg" width="100%" alt="Five records joined in a chain. Each record carries the hash of the one before it. The newest is gold."></a>
      <h3><a href="https://github.com/Surendra-4/veripura-system">VeriPura</a></h3>
      <p>A document-verification platform for food supply-chain compliance.</p>
      <p><a href="https://github.com/Surendra-4/veripura-system"><b>Code</b></a> &nbsp;·&nbsp; <a href="https://veripura-system.vercel.app"><b>Live demo</b></a></p>
    </td>
  </tr>
</table>

**The RAG Observatory** mixes BM25 with dense vectors and merges them with Reciprocal Rank Fusion. A cross-encoder then reranks the results. ChromaDB and FAISS sit behind one interface. It has a FastAPI backend, a Next.js front end and 1,000+ automated tests. In my FAISS benchmarks, HNSW served 100k vectors at p95 0.14 ms.

**VeriPura** reads PDFs, images and CSVs with OCR and scores each document for fraud risk. Every check goes into a tamper-evident, hash-chained record that anyone can look up. It runs on FastAPI and PostgreSQL, with JWT and Google OAuth2 login, on Docker and NGINX on a cloud VM.

## AI evaluation at Parsewave

Parsewave is a training-data and evaluation lab for frontier AI. My work there:

- **ShellBench** ([arXiv:2611.32946](https://arxiv.org/abs/2611.32946)). I am a co-author. It has 100 agent tasks in Docker environments, run on 12 LLMs across 5 agent harnesses. That is 53,100 rollouts in total.
- **AutomationBench Verified.** I worked with the team that audited Zapier's AutomationBench, 600 business-workflow agent tasks. The audit found serious flaws in the checks of 206 tasks. All were repaired and released.

## Project timeline

<img src="assets/timeline-light.svg#gh-light-mode-only" width="100%" alt="A timeline of my projects from 2025 to 2026: fatigue detection at NIT Rourkela, the RAG Observatory in two stretches, VeriPura, medical information extraction at IIIT Hyderabad, image restoration at IIT Goa, AutomationBench Verified, and ShellBench.">
<img src="assets/timeline-dark.svg#gh-dark-mode-only" width="100%" alt="A timeline of my projects from 2025 to 2026: fatigue detection at NIT Rourkela, the RAG Observatory in two stretches, VeriPura, medical information extraction at IIIT Hyderabad, image restoration at IIT Goa, AutomationBench Verified, and ShellBench.">

*Each line is a stretch of months. The RAG Observatory has two, joined by dots. From the left: fatigue detection at NIT Rourkela, the RAG Observatory, VeriPura, medical information extraction at IIIT Hyderabad, image restoration at IIT Goa, AutomationBench Verified, and ShellBench, which ends in gold.*

## Research

- **IIT Goa.** Image restoration. I reproduced DnCNN, DRUNet and Restormer in PyTorch to their published scores. Then I designed a small feature-fusion step that adds +0.53 dB PSNR at almost no extra compute.
- **IIIT Hyderabad, LTRC.** A medical information-extraction pipeline that uses OCR and vision-language models to turn clinical documents into structured records.
- **NIT Rourkela.** Fatigue detection from speech and thermal video.

## Tools I use

Python, PyTorch, Transformers, FastAPI, LangChain, LangGraph, FAISS, ChromaDB, PostgreSQL, Docker, GitHub Actions, TypeScript, Next.js and OpenCV.

## Say hi

I write about AI engineering on X as [@initlayers](https://x.com/initlayers), with 1.1M+ impressions so far.

If you want to talk about agent evals, benchmarks or retrieval, write to me at saisurendra.patthigulla@gmail.com.
