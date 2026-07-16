# Portfolio Sitemap & AI Toolkit Setup

Welcome to your portfolio architecture and AI tooling repository. This project contains the design assets, sitemap sketch, configured Claude Project details, and pressure-test outputs for your Week 1 deliverables.

## 📁 Repository Deliverables

- **Sitemap Sketch Diagram:** `sitemap_sketch.png` (Visual representation of the sitemap flow)
- **Claude Project Settings Screenshot:** `claude_project_screenshot.png` (Screenshot showing your Claude Project configuration)
- **Claude Project Instructions:** [claude_custom_instructions.txt](./claude_custom_instructions.txt) (Raw prompt for copy-pasting)
- **Pressure-Test Prompt & Output:** [pressure_test_prompt_and_output.md](./pressure_test_prompt_and_output.md) (Claude's pressure-testing analysis and our noted refinement)

---

## 🗺️ Portfolio sitemap Architecture

Our sitemap consists of exactly **4 pages**, each designed specifically to drive the conversion of your target audience to the target action:

1. **Landing / Hero Page:** 
   - *Role:* Landing
   - *Purpose:* Declares your Proof Claim immediately and guides the visitor to the technical case studies.
2. **Case Study: Agent Build:** 
   - *Role:* Verification
   - *Purpose:* Walks through the step-by-step implementation of an agentic AI system to prove your capability.
   - *Refinement:* We have embedded the Calendly booking widget directly at the bottom of this page to capture interest instantly.
3. **Context: About Me:** 
   - *Role:* Context
   - *Purpose:* Tells your career transition story, highlighting your AI skills and credentials.
4. **Action: Contact & Booking:** 
   - *Role:* Action
   - *Purpose:* Houses the standalone scheduling form for direct contact.

---

## 🛠️ The AI Fluency Toolkit Setup

Your primary tools are set up and active:
1. **Claude (Anthropic):** Main workspace, project tutor, and coding companion.
2. **ChatGPT (OpenAI):** Alternative brainstorming and concept generation.
3. **Gemini (Google):** Advanced reasoning, large context search, and repository reviews.
4. **Perplexity:** Search engine for real-time web research and package updates.

---

## 🚀 How to Push this Repository to GitHub

Since this is a new local repository, follow these steps to configure GitHub and push it to your account (`https://github.com/pranitha-r`):

1. **Create the repository on GitHub:**
   - Go to your GitHub dashboard and click **New Repository**.
   - Set the repository name to `portfolio-sitemap`.
   - Leave it **Public** or **Private** (as preferred). Do *not* check any options for README or `.gitignore` since they are already here.
   - Click **Create repository**.

2. **Run these commands in your local terminal:**
   Open PowerShell or Command Prompt, navigate to your project directory:
   ```powershell
   cd "C:\Users\rpran\.gemini\antigravity\scratch\portfolio-sitemap"
   ```

   Run the following commands to initialize and push:
   ```bash
   git init
   git add .
   git commit -m "feat: initial commit of sitemap and AI project configuration"
   git branch -M main
   git remote add origin https://github.com/pranitha-r/portfolio-sitemap.git
   git push -u origin main
   ```

   *Note: During the `git push` step, a pop-up window will appear asking you to sign in to GitHub via your browser (Git Credential Manager). Simply click 'Sign in with your browser' to authenticate securely.*
