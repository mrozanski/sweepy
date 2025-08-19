# Sweepy - n8n Link Harvest Workflow

> An n8n workflow for automated website link crawling and QA testing using the Link Harvest tool.

## What is Sweepy?

Sweepy is an n8n workflow that automates website link discovery and validation for quality assurance testing. It's designed to help teams:

- **Crawl websites systematically** to discover all internal links
- **Validate link integrity** during website migrations or updates
- **Generate comprehensive reports** of site structure and link patterns
- **Automate QA processes** with scheduled or triggered crawls

The workflow uses the [@dotsur/link-harvest](https://www.npmjs.com/package/@dotsur/link-harvest) package under the hood to perform deterministic, breadth-first crawling with rich metadata collection.

## Prerequisites

Before using Sweepy, you'll need:

1. **n8n installed locally** (see installation guides below)
2. **Node.js >= 20.0.0** 
3. **@dotsur/link-harvest package** installed globally:
   ```bash
   npm install -g @dotsur/link-harvest
   ```

## n8n Installation

### macOS Installation

**Option 1: Using npm (Recommended)**
```bash
npm install -g n8n
n8n start
```

**Option 2: Using Docker**
```bash
docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n
```

**Option 3: Using Desktop App**
- Download from [n8n.io/download](https://n8n.io/download)
- Install the .dmg file
- Launch n8n Desktop

📖 **Detailed macOS Guide:** [n8n Installation on macOS](https://docs.n8n.io/hosting/installation/npm/#macos)

### Windows Installation

**Option 1: Using npm (Recommended)**
```bash
npm install -g n8n
n8n start
```

**Option 2: Using Docker**
```bash
docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n
```

**Option 3: Using Desktop App**
- Download from [n8n.io/download](https://n8n.io/download)
- Install the .exe file
- Launch n8n Desktop

📖 **Detailed Windows Guide:** [n8n Installation on Windows](https://docs.n8n.io/hosting/installation/npm/#windows)

## Quick Start

1. **Import the Workflow**
   - Download `sweepy-workflow.json` from this repository
   - In n8n, go to **Workflows** → **Import from File**
   - Select the downloaded file and click **Import**

2. **Configure Input Parameters**
   - Open the Manual Trigger node
   - Set your crawl parameters:
     ```json
     {
       "start_url": "https://example.com",
       "domain": "example.com",
       "max_depth": 2,
       "max_pages": 1000,
       "local_dir": "/Users/sweepy/"
     }
     ```


3. **Execute the Workflow**
   - Set configuration values in the Config step
   - Click the **Execute Workflow** button
   - Monitor progress in the execution view
   - View results in the final output node

## Related Links

- 📦 **npm Package**: [@dotsur/link-harvest](https://www.npmjs.com/package/@dotsur/link-harvest)
- 🔧 **Source Code**: [Link Harvest GitHub](https://github.com/mrozanski/link-harvest)
- 📚 **n8n Documentation**: [docs.n8n.io](https://docs.n8n.io)
- 🏠 **n8n Homepage**: [n8n.io](https://n8n.io)

---

*Happy crawling!
