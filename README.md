# Cold-Chain Logistics – FDE Interactive Learning Pack

Seven self-contained interactive HTML modules progressing from FDE discovery through GitHub-based deployment and operational handover. `index.html` is the landing page and entry point for GitHub Pages.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome or Edge.
3. Choose a phase from the landing page.

No server, Python installation, database, API key or internet connection is required to use the learning pages.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `cold-chain-fde-learning`.
2. Extract this ZIP and upload **all files and folders inside it** to the repository root. Make sure `index.html` is directly in the root, not inside an extra nested folder.
3. Commit the files to the `main` branch.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for the Pages deployment to complete. Open the published URL shown in **Settings → Pages**. The landing page will load from `index.html`.

If you use a custom domain or a project repository, GitHub will show the correct published URL in Settings → Pages. Do not assume the URL; use the one GitHub displays.

## Interactivity
- Navigation across seven HTML pages
- Search/filter within each page
- Checklists with completion progress
- Browser-local persistence for checklist state and notes
- Knowledge check on each phase
- Print / Save as PDF

## Seven phases
1. Discovery & Stakeholder Alignment
2. Problem Framing & Value Hypothesis
3. Solution Architecture & Data Discovery
4. Data Foundation, Security & Integrations
5. Agentic AI, RAG & Application Engineering
6. Testing, Evaluation & Operational Readiness
7. GitHub, Deployment & FDE Handover

## Important distinction
This GitHub Pages site hosts only the static HTML training guide. It does not deploy or run the Python Streamlit Cold-Chain Logistics application, SQL Server, Pinecone or LangGraph backend. The supplied application deployment workflow is a separate deployment to an EC2 host.

## Repository alignment and security
The guide is based on the supplied Cold-Chain Logistics FDE repository and its instructions, SOP, ingestion scripts, SQL security script, agent tools, orchestrator, Streamlit UI, requirements and GitHub Actions workflow.

The original project instructions contain example credentials. They are not reproduced as reusable credentials here. Rotate credentials that may have been shared or committed, and use approved secret storage for real deployments.
