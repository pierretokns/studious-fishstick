# Hybrid Medical Research Platform Architecture Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Transform the current Cloudflare Workers-based medical research API into a bulletproof hybrid platform with Docker development, Cloudflare production deployment, and robust external MCP hosting

**Architecture:** Unified Cloudflare-native architecture with Docker Compose for local development and Cloudflare Workers + Containers for production, deploying MCP services as Cloudflare Containers with D1 database, Vectorize for storage, and Workers AI for inference

**Tech Stack:**
- **Development**: Docker, Docker Compose, Node.js/Express, PostgreSQL, Redis, React, Nginx
- **Production**: Cloudflare Workers + Containers, D1, Vectorize, Workers AI, KV, R2, Pages
- **MCP Services**: Cloudflare Containers (healthcare-mcp, academic-search-mcp, mercmedpub)

---

## Executive Summary

### Current Problems Identified
1. **MCP Tool Failures**: PubMed API key issues, parameter parsing bugs, external API dependencies
2. **Self-Hosting Burden**: Building and maintaining 9 MCP tools is complex and error-prone
3. **Development vs Production Gap**: No local development environment, debugging difficulties
4. **No Frontend**: Missing user interface for the powerful backend API
5. **Agent/Skills Conflicts**: Claude Flow vs Superpowers causing confusion
6. **Deployment Complexity**: Need both local development AND rapid Cloudflare production deployment

### Proposed Solution
Adopt a unified Cloudflare-native architecture that:
- **Uses MCP Services as Cloudflare Containers**: Deploy healthcare-mcp, academic-search-mcp, mercmedpub as Cloudflare Containers
- **Dual Deployment**: Docker for local development, Cloudflare Workers + Containers for production
- **Unified API Layer**: Abstract differences between development and production environments
- **Modern Frontend**: React with Cloudflare Pages deployment
- **Cloud-Native Database**: Use D1, Vectorize, KV, and Workers AI
- **Zero Infrastructure**: All services hosted on Cloudflare platform with automatic scaling

## Architecture Overview

### Development Environment (Docker)
```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer (Nginx)                │
├─────────────────────────────────────────────────────────┤
│                    Frontend (React Dev)                 │
├─────────────────────────────────────────────────────────┤
│                  Backend API Gateway                    │
│                   (Express.js + CORS)                    │
├─────────────────────────────────────────────────────────┤
│                External MCP Proxy Layer                 │
│        (healthcare-mcp, academic-search, mercmedpub)    │
├─────────────────────────────────────────────────────────┤
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │
│   │ PostgreSQL  │ │    Redis    │ │    ChromaDB         │ │
│   │ (Metadata)  │ │   (Cache)   │ │  (Vector Store)     │ │
│   └─────────────┘ └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Production Environment (Cloudflare)
```
┌─────────────────────────────────────────────────────────┐
│               Cloudflare Pages (Frontend)               │
├─────────────────────────────────────────────────────────┤
│              Cloudflare Workers (API Gateway)           │
│                   + Workers AI Layer                     │
├─────────────────────────────────────────────────────────┤
│              Cloudflare Containers (MCP Services)        │
│  ┌─────────────┐ ┌─────────────────┐ ┌───────────────┐   │
│  │healthcare-mcp│ │academic-search  │ │  mercmedpub   │   │
│  │   (9 tools) │ │    (3 tools)    │ │ (AI search)   │   │
│  └─────────────┘ └─────────────────┘ └───────────────┘   │
├─────────────────────────────────────────────────────────┤
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │
│   │ Cloudflare  │ │Cloudflare   │ │   Cloudflare        │ │
│   │      D1     │ │      KV     │ │   Vectorize         │ │
│   │ (Metadata)  │ │   (Cache)   │ │  (Vector Store)     │ │
│   └─────────────┘ └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## External MCP Services Integration

### 1. Healthcare MCP (Cicatriiz/healthcare-mcp-public)
**Tools Available:**
- FDA drug lookup
- PubMed research search
- Health topics from Health.gov
- Clinical trials search
- ICD-10 code lookup
- medRxiv preprint search
- NCBI Bookshelf search
- Medical calculator
- DICOM metadata extraction

**Integration:** Replace 9/10 of our current MCP tools with this battle-tested implementation

### 2. Academic Search MCP (afrise/academic-search-mcp-server)
**Tools Available:**
- `search_papers` - Semantic Scholar API integration
- `fetch_paper_details` - Detailed paper metadata
- `search_by_topic` - Topic-based paper discovery

**Integration:** Enhance literature search with Semantic Scholar database

### 3. Medical Publishing MCP (tsomerville2/mercmedpub)
**Tools Available:**
- AI-powered PubMed search with 35M+ articles
- Smart filtering (date ranges, open access, clinical trials)
- AI-generated summaries and analysis
- Web interface + REST API

**Integration:** Advanced AI-powered search capabilities and summaries

## Cloudflare Services Mapping

### Database Layer
| Development | Production | Purpose |
|-------------|------------|---------|
| PostgreSQL | Cloudflare D1 | Metadata storage (papers, users, search history) |
| Redis | Cloudflare KV | Caching layer for API responses and session data |
| ChromaDB | Cloudflare Vectorize | Vector storage for semantic search capabilities |

### AI & Compute
| Development | Production | Purpose |
|-------------|------------|---------|
| Local ML models | Workers AI | Text embeddings, classification, summarization |
| Local inference | Workers AI | Real-time AI inference with serverless GPUs |

### Storage
| Development | Production | Purpose |
|-------------|------------|---------|
| Local file system | Cloudflare R2 | Paper PDFs, media files, large assets |

### Frontend
| Development | Production | Purpose |
|-------------|------------|---------|
| React Dev Server | Cloudflare Pages | SPA deployment with edge caching |

## Service Breakdown

### 1. Frontend (React + Cloudflare Pages)
- **Purpose**: User interface for medical research queries
- **Tech**: React 18 + TypeScript + Vite
- **Features**: Search interface, results visualization, paper management
- **Development**: Local dev server with hot reload
- **Production**: Cloudflare Pages with edge optimization

### 2. API Gateway (Express.js + Cloudflare Workers)
- **Purpose**: Request routing, authentication, MCP proxying
- **Tech**: Express.js (dev) / Cloudflare Workers (prod)
- **Features**: API versioning, request validation, error handling
- **Key Function**: Abstract MCP service communication from frontend

### 3. Cloudflare Containers (MCP Services)
- **Purpose**: Host MCP services as Cloudflare Containers with Durable Objects
- **Container Services**:
  - healthcare-mcp (9 medical tools) - FDA, PubMed, Clinical Trials, ICD-10, etc.
  - academic-search-mcp (3 tools) - Semantic Scholar integration
  - mercmedpub (AI-powered search) - 35M+ PubMed articles with AI analysis
- **Features**: Auto-scaling, global edge deployment, Durable Object management

### 4. AI Enhancement Layer (Workers AI)
- **Purpose**: Enhanced search with embeddings and AI analysis
- **Features**: Paper similarity search, automated summarization, relevance ranking
- **Integration**: Workers AI for text embeddings and generation

### 5. Search Orchestration Service
- **Purpose**: Multi-source search orchestration and ranking
- **Tech**: Node.js (dev) / Workers (prod)
- **Features**: Unified search results, relevance ranking, intelligent caching

## Implementation Plan

### Phase 1: Cloudflare Containers for MCP Services (Days 1-3)

#### Task 1: Containerize External MCP Services for Cloudflare

**Files:**
- Create: `cloudflare/containers/healthcare-mcp/Dockerfile`
- Create: `cloudflare/containers/academic-search/Dockerfile`
- Create: `cloudflare/containers/mercmedpub/Dockerfile`
- Create: `cloudflare/workers/api/src/containerRouter.js`
- Create: `cloudflare/wrangler.containers.toml`
- Create: `cloudflare/containers/src/HealthcareContainer.js`

**Step 1: Create Healthcare MCP Dockerfile for Cloudflare**

```dockerfile
# cloudflare/containers/healthcare-mcp/Dockerfile
FROM node:18-alpine

WORKDIR /app

# Clone and setup healthcare-mcp
RUN apk add --no-cache git
RUN git clone https://github.com/Cicatriiz/healthcare-mcp-public.git .
RUN npm ci --only=production

# Expose port for Durable Object
EXPOSE 8080

# Start MCP server with stdio interface
CMD ["npm", "start"]
```

**Step 2: Create Academic Search MCP Dockerfile**

```dockerfile
# cloudflare/containers/academic-search/Dockerfile
FROM node:18-alpine

WORKDIR /app

# Clone and setup academic-search-mcp-server
RUN apk add --no-cache git
RUN git clone https://github.com/afrise/academic-search-mcp-server.git .
RUN npm ci --only=production

EXPOSE 8080

CMD ["npm", "start"]
```

**Step 3: Create MercMedPub Dockerfile**

```dockerfile
# cloudflare/containers/mercmedpub/Dockerfile
FROM python:3.11-alpine

WORKDIR /app

# Install system dependencies
RUN apk add --no-cache gcc musl-dev

# Clone and setup mercmedpub
RUN git clone https://github.com/tsomerville2/mercmedpub.git .
RUN pip install -r requirements.txt

EXPOSE 8000

CMD ["python", "app.py"]
```

**Step 4: Create Cloudflare Container configuration**

```toml
# cloudflare/wrangler.containers.toml
name = "medresearch-mcp-containers"
main = "workers/api/src/index.js"
compatibility_date = "2024-01-01"

# Healthcare MCP Container
[[containers]]
name = "healthcare-mcp"
max_instances = 3
class_name = "HealthcareContainer"
image = "./containers/healthcare-mcp/Dockerfile"

# Academic Search Container
[[containers]]
name = "academic-search-mcp"
max_instances = 2
class_name = "AcademicSearchContainer"
image = "./containers/academic-search/Dockerfile"

# MercMedPub Container
[[containers]]
name = "mercmedpub"
max_instances = 2
class_name = "MercMedPubContainer"
image = "./containers/mercmedpub/Dockerfile"

# Durable Object bindings
[[durable_objects.bindings]]
name = "HEALTHCARE_CONTAINER"
class_name = "HealthcareContainer"

[[durable_objects.bindings]]
name = "ACADEMIC_CONTAINER"
class_name = "AcademicSearchContainer"

[[durable_objects.bindings]]
name = "MERCMEDPUB_CONTAINER"
class_name = "MercMedPubContainer"
```

**Step 5: Create Container Router for Workers**

```javascript
// cloudflare/workers/api/src/containerRouter.js
export class ContainerRouter {
  constructor(env) {
    this.env = env;
    this.containers = {
      healthcare: env.HEALTHCARE_CONTAINER,
      academic: env.ACADEMIC_CONTAINER,
      mercmedpub: env.MERCMEDPUB_CONTAINER,
    };
  }

  async routeToContainer(service, path, request) {
    const container = this.containers[service];
    if (!container) {
      throw new Error(`Unknown service: ${service}`);
    }

    const containerUrl = `https://container/${service}/${path}`;

    try {
      const response = await fetch(containerUrl, {
        method: request.method,
        headers: request.headers,
        body: request.body,
      });

      return response;
    } catch (error) {
      console.error(`Container ${service} error:`, error);
      return new Response(
        JSON.stringify({ error: 'Container temporarily unavailable' }),
        { status: 503, headers: { 'Content-Type': 'application/json' } }
      );
    }
  }

  async getMCPTools(service) {
    const response = await this.routeToContainer(service, 'tools', new Request('https://example.com/tools'));
    return await response.json();
  }

  async callMCPTool(service, toolName, args) {
    const request = new Request(`https://example.com/tools/${toolName}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(args),
    });

    const response = await this.routeToContainer(service, `tools/${toolName}`, request);
    return await response.json();
  }
}
```

**Step 6: Update Workers API to use Container Router**

```javascript
// cloudflare/workers/api/src/index.js (updated)
import { ContainerRouter } from './containerRouter.js';

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const containerRouter = new ContainerRouter(env);

    // CORS headers
    const corsHeaders = {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    };

    // Handle CORS preflight
    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }

    // Route handling
    if (url.pathname === '/health') {
      return handleHealth(env);
    }

    // MCP Container routes
    if (url.pathname.startsWith('/api/v1/mcp/')) {
      return handleMCPContainers(request, containerRouter, corsHeaders);
    }

    if (url.pathname.startsWith('/api/v1/search/')) {
      return handleSearch(request, env, corsHeaders);
    }

    return new Response('Not Found', { status: 404, headers: corsHeaders });
  },
};

async function handleMCPContainers(request, containerRouter, corsHeaders) {
  const url = new URL(request.url);

  // List all tools from all containers
  if (url.pathname === '/api/v1/mcp/tools' && request.method === 'GET') {
    const allTools = [];

    try {
      // Get tools from each container
      const healthcareTools = await containerRouter.getMCPTools('healthcare');
      const academicTools = await containerRouter.getMCPTools('academic');
      const mercmedpubTools = await containerRouter.getMCPTools('mercmedpub');

      allTools.push(
        ...healthcareTools.tools.map(tool => ({ ...tool, service: 'healthcare' })),
        ...academicTools.tools.map(tool => ({ ...tool, service: 'academic' })),
        ...mercmedpubTools.tools.map(tool => ({ ...tool, service: 'mercmedpub' }))
      );

      return new Response(JSON.stringify({ tools: allTools }), {
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    } catch (error) {
      return new Response(JSON.stringify({ error: error.message }), {
        status: 500,
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    }
  }

  // Execute tool in specific container
  if (url.pathname.match(/^\/api\/v1\/mcp\/tools\/\w+$/) && request.method === 'POST') {
    const toolId = url.pathname.split('/').pop();
    const args = await request.json();

    // Determine service from toolId (e.g., "healthcare_pubmed_search")
    let service = 'healthcare'; // default
    if (toolId.startsWith('academic_')) service = 'academic';
    else if (toolId.startsWith('mercmedpub_')) service = 'mercmedpub';
    else if (toolId.startsWith('search_') || toolId.includes('paper')) service = 'academic';

    try {
      const result = await containerRouter.callMCPTool(service, toolId.replace(/^[^_]+_/, ''), args);
      return new Response(JSON.stringify(result), {
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    } catch (error) {
      return new Response(JSON.stringify({ error: error.message }), {
        status: 500,
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    }
  }
}
```

**Step 7: Create Durable Object classes for containers**

```javascript
// cloudflare/containers/src/HealthcareContainer.js
export class HealthcareContainer {
  async fetch(request, env, ctx) {
    // This Durable Object manages the healthcare-mcp container
    return new Response('Healthcare MCP Container');
  }
}

export class AcademicSearchContainer {
  async fetch(request, env, ctx) {
    // This Durable Object manages the academic-search-mcp container
    return new Response('Academic Search MCP Container');
  }
}

export class MercMedPubContainer {
  async fetch(request, env, ctx) {
    // This Durable Object manages the mercmedpub container
    return new Response('MercMedPub MCP Container');
  }
}
```

**Step 8: Test Cloudflare Containers deployment**

Run: `cd cloudflare && wrangler deploy --config wrangler.containers.toml`

Run: `curl https://medresearch-mcp-containers.your-subdomain.workers.dev/api/v1/mcp/tools`
Expected: JSON response with tools from all Cloudflare Containers

**Step 9: Commit Cloudflare Containers implementation**

```bash
git add cloudflare/containers/ cloudflare/workers/api/src/containerRouter.js cloudflare/wrangler.containers.toml
git commit -m "feat: implement MCP services as Cloudflare Containers"
```

#### Task 2: Cloudflare Workers Production Setup

**Files:**
- Create: `cloudflare/wrangler.toml`
- Create: `cloudflare/workers/api/src/index.js`
- Create: `cloudflare/d1/schema.sql`
- Create: `cloudflare/vectorize/config.js`
- Create: `scripts/deploy-prod.sh`

**Step 1: Create Cloudflare Workers configuration**

```toml
# cloudflare/wrangler.toml
name = "medresearch-api-prod"
main = "workers/api/src/index.js"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]

[[d1_databases]]
binding = "DB"
database_name = "medresearch-prod"
database_id = "your-d1-database-id"

[[kv_namespaces]]
binding = "CACHE"
id = "your-kv-namespace-id"
preview_id = "your-kv-preview-id"

[[vectorize.indexes]]
binding = "VECTORS"
index_name = "medresearch-vectors"

[vars]
ENVIRONMENT = "production"
NCBI_API_KEY = ""
OPENAI_API_KEY = ""
```

**Step 2: Create Workers API implementation**

```javascript
// cloudflare/workers/api/src/index.js
import { MCPProxyService } from '../../shared/mcp-proxy.js';

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const mcpProxy = new MCPProxyService(env);

    // CORS headers
    const corsHeaders = {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    };

    // Handle CORS preflight
    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: corsHeaders });
    }

    // Route handling
    if (url.pathname === '/health') {
      return handleHealth(env);
    }

    if (url.pathname.startsWith('/api/v1/mcp/')) {
      return handleMCPProxy(request, mcpProxy, corsHeaders);
    }

    if (url.pathname.startsWith('/api/v1/search/')) {
      return handleSearch(request, env, corsHeaders);
    }

    return new Response('Not Found', { status: 404, headers: corsHeaders });
  },
};

async function handleMCPProxy(request, mcpProxy, corsHeaders) {
  const url = new URL(request.url);

  if (url.pathname === '/api/v1/mcp/tools' && request.method === 'GET') {
    const tools = await mcpProxy.listAllTools();
    return new Response(JSON.stringify({ tools }), {
      headers: { 'Content-Type': 'application/json', ...corsHeaders }
    });
  }

  if (url.pathname.match(/^\/api\/v1\/mcp\/tools\/\w+$/) && request.method === 'POST') {
    const toolId = url.pathname.split('/').pop();
    const args = await request.json();

    try {
      const result = await mcpProxy.callTool(toolId, args);
      return new Response(JSON.stringify(result), {
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    } catch (error) {
      return new Response(JSON.stringify({ error: error.message }), {
        status: 500,
        headers: { 'Content-Type': 'application/json', ...corsHeaders }
      });
    }
  }
}
```

**Step 3: Create D1 database schema for production**

```sql
-- cloudflare/d1/schema.sql
CREATE TABLE IF NOT EXISTS papers (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  authors TEXT,
  abstract TEXT,
  doi TEXT,
  pmid TEXT,
  publication_date TEXT,
  journal TEXT,
  source TEXT,
  created_at INTEGER DEFAULT (strftime('%s', 'now'))
);

CREATE TABLE IF NOT EXISTS search_history (
  id TEXT PRIMARY KEY,
  query TEXT NOT NULL,
  filters TEXT,
  result_count INTEGER,
  created_at INTEGER DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_papers_pmid ON papers(pmid);
CREATE INDEX IF NOT EXISTS idx_papers_created_at ON papers(created_at);
```

**Step 4: Create production deployment script**

```bash
#!/bin/bash
# scripts/deploy-prod.sh

echo "🚀 Deploying Medical Research Platform to Cloudflare..."

# Deploy D1 database
echo "📊 Deploying D1 database..."
wrangler d1 execute medresearch-prod --file=cloudflare/d1/schema.sql

# Deploy Vectorize index
echo "🔍 Setting up Vectorize index..."
wrangler vectorize create medresearch-vectors --dimensions=1536 --metric=cosine

# Deploy MCP Containers (this may take a few minutes for first deployment)
echo "📦 Deploying MCP Containers..."
cd cloudflare
wrangler deploy --config wrangler.containers.toml

# Deploy Workers API
echo "⚡ Deploying Workers API..."
cd workers
wrangler deploy

# Deploy frontend to Pages
echo "🌐 Deploying frontend to Pages..."
cd ../../frontend
npm run build
wrangler pages deploy dist --project-name=medresearch-frontend

echo "✅ Deployment complete!"
echo "🌍 Frontend: https://medresearch-frontend.pages.dev"
echo "🔧 API: https://medresearch-api-prod.your-subdomain.workers.dev"
echo "📦 MCP Containers: https://medresearch-mcp-containers.your-subdomain.workers.dev"
echo ""
echo "📋 MCP Services Status:"
echo "  - Healthcare MCP: 9 medical tools available"
echo "  - Academic Search: Semantic Scholar integration active"
echo "  - MercMedPub: AI-powered PubMed search ready"
```

**Step 5: Test production deployment**

Run: `chmod +x scripts/deploy-prod.sh && ./scripts/deploy-prod.sh`

Run: `curl https://medresearch-api-prod.your-subdomain.workers.dev/health`
Expected: Health check response from Workers API

**Step 6: Commit Cloudflare production setup**

```bash
git add cloudflare/ scripts/deploy-prod.sh
git commit -m "feat: add Cloudflare Workers production deployment"
```

### Phase 2: Docker Environment Setup (Days 4-6)

#### Task 3: Docker Development Environment

**Step 1: Create Docker Compose configuration**

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: medresearch
      POSTGRES_USER: meduser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  chromadb:
    image: chromadb/chroma:latest
    ports:
      - "8000:8000"
    volumes:
      - chromadb_data:/chroma/chroma

  backend:
    build:
      context: .
      dockerfile: Dockerfile.backend
    environment:
      - DATABASE_URL=postgresql://meduser:${DB_PASSWORD}@postgres:5432/medresearch
      - REDIS_URL=redis://redis:6379
      - CHROMA_URL=http://chromadb:8000
      - NODE_ENV=development
    ports:
      - "3001:3001"
    depends_on:
      - postgres
      - redis
      - chromadb
    volumes:
      - ./src:/app/src
      - ./package.json:/app/package.json

  frontend:
    build:
      context: .
      dockerfile: Dockerfile.frontend
    ports:
      - "3000:80"
    depends_on:
      - backend

volumes:
  postgres_data:
  redis_data:
  chromadb_data:
```

**Step 2: Run configuration to verify setup**

Run: `docker-compose config`
Expected: Valid YAML configuration output

**Step 3: Create backend Dockerfile**

```dockerfile
# Dockerfile.backend
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3001

CMD ["npm", "start"]
```

**Step 4: Create frontend Dockerfile**

```dockerfile
# Dockerfile.frontend
FROM node:18-alpine as build

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY config/nginx/default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Step 5: Create environment configuration**

```bash
# .env.example
DB_PASSWORD=secure_password_here
NCBI_API_KEY=your_ncbi_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

**Step 6: Initialize Git and commit**

```bash
git add docker-compose.yml Dockerfile.* .dockerignore config/ .env.example
git commit -m "feat: add Docker containerization infrastructure"
```

#### Task 2: Database Schema Design

**Files:**
- Create: `scripts/init.sql`
- Create: `src/database/migrations/001_initial_schema.sql`
- Create: `src/database/seeds/test_data.sql`

**Step 1: Write initial database schema**

```sql
-- scripts/init.sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Papers table
CREATE TABLE papers (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    title TEXT NOT NULL,
    authors TEXT[],
    abstract TEXT,
    doi VARCHAR(255),
    pubmed_id VARCHAR(50),
    publication_date DATE,
    journal VARCHAR(255),
    pdf_url TEXT,
    full_text_vector TSVECTOR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Search history table
CREATE TABLE search_history (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id),
    query TEXT NOT NULL,
    filters JSONB,
    result_count INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Search results cache table
CREATE TABLE search_cache (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    query_hash VARCHAR(255) UNIQUE NOT NULL,
    query_params JSONB,
    results JSONB,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_papers_pubmed_id ON papers(pubmed_id);
CREATE INDEX idx_papers_publication_date ON papers(publication_date);
CREATE INDEX idx_search_history_user_id ON search_history(user_id);
CREATE INDEX idx_search_cache_query_hash ON search_cache(query_hash);
CREATE INDEX idx_papers_full_text ON papers USING gin(full_text_vector);
```

**Step 2: Test database connection**

Run: `docker-compose up -d postgres && sleep 5 && docker-compose exec postgres psql -U meduser -d medresearch -c "\dt"`
Expected: List of 4 tables (users, papers, search_history, search_cache)

**Step 3: Commit database schema**

```bash
git add scripts/ src/database/
git commit -m "feat: add PostgreSQL database schema"
```

### Phase 2: Backend API Implementation (Days 4-7)

#### Task 3: API Gateway Foundation

**Files:**
- Create: `src/api/app.js`
- Create: `src/api/middleware/auth.js`
- Create: `src/api/middleware/rateLimit.js`
- Create: `src/api/routes/health.js`
- Create: `src/api/config/database.js`

**Step 1: Write Express.js application setup**

```javascript
// src/api/app.js
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const { Pool } = require('pg');

const healthRoutes = require('./routes/health');
const searchRoutes = require('./routes/search');
const papersRoutes = require('./routes/papers');
const mcpRoutes = require('./routes/mcp');

const app = express();
const PORT = process.env.PORT || 3001;

// Database connection
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true,
}));

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
});
app.use(limiter);

// Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Make database available to routes
app.use((req, res, next) => {
  req.db = pool;
  next();
});

// Routes
app.use('/health', healthRoutes);
app.use('/api/v1/search', searchRoutes);
app.use('/api/v1/papers', papersRoutes);
app.use('/api/v1/mcp', mcpRoutes);

// Error handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({
    error: 'Internal server error',
    message: process.env.NODE_ENV === 'development' ? err.message : undefined,
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

if (require.main === module) {
  app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
  });
}

module.exports = app;
```

**Step 2: Write health check route**

```javascript
// src/api/routes/health.js
const express = require('express');
const redis = require('redis');

const router = express.Router();

// Redis client
const redisClient = redis.createClient({
  url: process.env.REDIS_URL || 'redis://localhost:6379',
});

router.get('/', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    services: {},
  };

  try {
    // Check database
    const dbResult = await req.db.query('SELECT NOW()');
    health.services.database = 'connected';
  } catch (error) {
    health.services.database = 'disconnected';
    health.status = 'unhealthy';
  }

  try {
    // Check Redis
    await redisClient.ping();
    health.services.redis = 'connected';
  } catch (error) {
    health.services.redis = 'disconnected';
    health.status = 'unhealthy';
  }

  const statusCode = health.status === 'healthy' ? 200 : 503;
  res.status(statusCode).json(health);
});

module.exports = router;
```

**Step 3: Test API gateway startup**

Run: `docker-compose up backend`
Expected: "Server running on port 3001"

**Step 4: Test health endpoint**

Run: `curl http://localhost:3001/health`
Expected: JSON response with health status

**Step 5: Commit API gateway foundation**

```bash
git add src/api/
git commit -m "feat: implement API gateway with health checks"
```

#### Task 4: MCP Tools Service Implementation

**Files:**
- Create: `src/services/mcp/MCPServer.js`
- Create: `src/services/mcp/tools/PubMedTool.js`
- Create: `src/services/mcp/tools/ClinicalTrialsTool.js`
- Create: `src/services/mcp/tools/FDATool.js`
- Modify: `src/api/routes/mcp.js`

**Step 1: Write MCP server foundation**

```javascript
// src/services/mcp/MCPServer.js
const { Server } = require('@modelcontextprotocol/sdk/server/index.js');
const { StdioServerTransport } = require('@modelcontextprotocol/sdk/server/stdio.js');
const PubMedTool from './tools/PubMedTool.js';
const ClinicalTrialsTool from './tools/ClinicalTrialsTool.js';
const FDATool from './tools/FDATool.js';

class MedicalMCPServer {
  constructor() {
    this.server = new Server(
      {
        name: 'medical-research-server',
        version: '1.0.0',
      },
      {
        capabilities: {
          tools: {},
        },
      }
    );

    this.tools = {
      pubmed: new PubMedTool(),
      clinicalTrials: new ClinicalTrialsTool(),
      fda: new FDATool(),
    };

    this.setupToolHandlers();
  }

  setupToolHandlers() {
    this.server.setRequestHandler('tools/list', async () => {
      const toolList = Object.entries(this.tools).map(([name, tool]) => ({
        name,
        description: tool.description,
        inputSchema: tool.inputSchema,
      }));
      return { tools: toolList };
    });

    this.server.setRequestHandler('tools/call', async (request) => {
      const { name, arguments: args } = request.params;
      const tool = this.tools[name];

      if (!tool) {
        throw new Error(`Unknown tool: ${name}`);
      }

      try {
        const result = await tool.execute(args);
        return { content: [{ type: 'text', text: JSON.stringify(result, null, 2) }] };
      } catch (error) {
        return {
          content: [{ type: 'text', text: JSON.stringify({ error: error.message }, null, 2) }],
          isError: true,
        };
      }
    });
  }

  async run() {
    const transport = new StdioServerTransport();
    await this.server.connect(transport);
    console.error('Medical MCP server running on stdio');
  }
}

// For direct API usage
class MedicalMCPService {
  constructor() {
    this.tools = {
      pubmed: new PubMedTool(),
      clinicalTrials: new ClinicalTrialsTool(),
      fda: new FDATool(),
    };
  }

  async callTool(toolName, args) {
    const tool = this.tools[toolName];
    if (!tool) {
      throw new Error(`Unknown tool: ${toolName}`);
    }
    return await tool.execute(args);
  }

  listTools() {
    return Object.entries(this.tools).map(([name, tool]) => ({
      name,
      description: tool.description,
      inputSchema: tool.inputSchema,
    }));
  }
}

module.exports = { MedicalMCPServer, MedicalMCPService };
```

**Step 2: Write PubMed tool with proper API key management**

```javascript
// src/services/mcp/tools/PubMedTool.js
const axios = require('axios');
const crypto = require('crypto');

class PubMedTool {
  constructor() {
    this.name = 'pubmed';
    this.description = 'Search biomedical literature from PubMed database';
    this.apiKey = process.env.NCBI_API_KEY || '';
    this.baseURL = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils';
    this.maxRetries = 3;
    this.rateLimitDelay = 340; // NCBI allows 3 requests per second without API key
  }

  get inputSchema() {
    return {
      type: 'object',
      properties: {
        query: {
          type: 'string',
          description: 'Search terms for PubMed search',
        },
        maxResults: {
          type: 'number',
          description: 'Maximum number of results to return (1-200)',
          minimum: 1,
          maximum: 200,
          default: 10,
        },
        sortBy: {
          type: 'string',
          enum: ['relevance', 'date', 'author'],
          description: 'Sort order for results',
          default: 'relevance',
        },
      },
      required: ['query'],
    };
  }

  async execute(args) {
    const { query, maxResults = 10, sortBy = 'relevance' } = args;

    if (!query || query.trim().length === 0) {
      throw new Error('Query is required and cannot be empty');
    }

    if (maxResults < 1 || maxResults > 200) {
      throw new Error('maxResults must be between 1 and 200');
    }

    try {
      // Step 1: Search for article IDs
      const searchResponse = await this.makeRequest('/esearch.fcgi', {
        db: 'pubmed',
        term: query,
        retmode: 'json',
        retmax: maxResults,
        sort: this.getSortParam(sortBy),
      });

      if (!searchResponse.esearchresult?.idlist?.length) {
        return {
          query,
          totalResults: 0,
          results: [],
          message: 'No articles found matching your search criteria',
        };
      }

      const pmids = searchResponse.esearchresult.idlist;
      const totalCount = parseInt(searchResponse.esearchresult.count);

      // Step 2: Fetch article summaries
      const summaryResponse = await this.makeRequest('/esummary.fcgi', {
        db: 'pubmed',
        id: pmids.join(','),
        retmode: 'json',
      });

      // Step 3: Format results
      const results = this.formatSearchResults(pmids, summaryResponse.result);

      return {
        query,
        totalResults: totalCount,
        returnedResults: results.length,
        results,
        source: 'NCBI PubMed',
        timestamp: new Date().toISOString(),
      };
    } catch (error) {
      console.error('PubMed search error:', error);
      throw new Error(`PubMed search failed: ${error.message}`);
    }
  }

  async makeRequest(endpoint, params) {
    const url = `${this.baseURL}${endpoint}`;

    // Add API key if available
    if (this.apiKey) {
      params.api_key = this.apiKey;
    }

    for (let attempt = 0; attempt < this.maxRetries; attempt++) {
      try {
        // Rate limiting
        if (attempt > 0) {
          await this.delay(this.rateLimitDelay * (attempt + 1));
        }

        const response = await axios.get(url, {
          params,
          timeout: 10000,
          headers: {
            'User-Agent': 'medical-research-platform/1.0',
          },
        });

        return response.data;
      } catch (error) {
        if (attempt === this.maxRetries - 1) {
          throw error;
        }

        // Retry on rate limit or server errors
        if (error.response?.status === 429 || error.response?.status >= 500) {
          continue;
        }

        throw error;
      }
    }
  }

  getSortParam(sortBy) {
    const sortMap = {
      relevance: 'relevance',
      date: 'date+completed',
      author: 'author+sort',
    };
    return sortMap[sortBy] || 'relevance';
  }

  formatSearchResults(pmids, summaries) {
    return pmids.map(pmid => {
      const summary = summaries[pmid];
      if (!summary) {
        return null;
      }

      return {
        pmid: pmid,
        title: summary.title?.replace(/<[^>]*>/g, '') || '',
        authors: summary.authors?.map(author => author.name) || [],
        journal: summary.source || '',
        publicationDate: summary.pubdate || '',
        abstract: summary.abstract?.text || '',
        doi: summary.elocationid?.match(/doi: ([^\s]+)/)?.[1] || '',
        pubTypes: summary.pubtype || [],
        articleIds: summary.articleids || [],
      };
    }).filter(Boolean);
  }

  delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

module.exports = PubMedTool;
```

**Step 3: Write MCP API routes**

```javascript
// src/api/routes/mcp.js
const express = require('express');
const { MedicalMCPService } = require('../services/mcp/MCPServer.js');

const router = express.Router();
const mcpService = new MedicalMCPService();

// List available MCP tools
router.get('/tools', (req, res) => {
  try {
    const tools = mcpService.listTools();
    res.json({ tools });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Execute MCP tool
router.post('/tools/:toolName', async (req, res) => {
  try {
    const { toolName } = req.params;
    const args = req.body;

    const result = await mcpService.callTool(toolName, args);
    res.json({ result });
  } catch (error) {
    res.status(500).json({
      error: error.message,
      tool: req.params.toolName,
      args: req.body,
    });
  }
});

// Batch tool execution
router.post('/batch', async (req, res) => {
  try {
    const { tools } = req.body; // Array of { toolName, args } objects

    if (!Array.isArray(tools)) {
      return res.status(400).json({ error: 'tools must be an array' });
    }

    const results = await Promise.all(
      tools.map(async ({ toolName, args }) => {
        try {
          const result = await mcpService.callTool(toolName, args);
          return { toolName, result, success: true };
        } catch (error) {
          return { toolName, error: error.message, success: false };
        }
      })
    );

    res.json({ results });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

**Step 4: Test MCP service**

Run: `curl -X GET http://localhost:3001/api/v1/mcp/tools`
Expected: JSON list of available MCP tools

**Step 5: Test PubMed tool execution**

Run: `curl -X POST http://localhost:3001/api/v1/mcp/tools/pubmed -H "Content-Type: application/json" -d '{"query":"cancer immunotherapy","maxResults":5}'`
Expected: JSON response with PubMed search results

**Step 6: Commit MCP service implementation**

```bash
git add src/services/mcp/ src/api/routes/mcp.js
git commit -m "feat: implement MCP tools service with PubMed integration"
```

### Phase 3: Frontend Implementation (Days 8-10)

#### Task 5: React Frontend Foundation

**Files:**
- Create: `frontend/package.json`
- Create: `frontend/src/App.tsx`
- Create: `frontend/src/components/SearchForm.tsx`
- Create: `frontend/src/components/ResultsList.tsx`
- Create: `frontend/src/types/api.ts`

**Step 1: Create frontend package.json**

```json
{
  "name": "medresearch-frontend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.8.0",
    "axios": "^1.3.0",
    "@mui/material": "^5.11.0",
    "@mui/icons-material": "^5.11.0",
    "@emotion/react": "^11.10.0",
    "@emotion/styled": "^11.10.0",
    "react-query": "^3.39.0",
    "react-hook-form": "^7.43.0",
    "recharts": "^2.5.0"
  },
  "devDependencies": {
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "@vitejs/plugin-react": "^3.1.0",
    "typescript": "^4.9.0",
    "vite": "^4.1.0"
  }
}
```

**Step 2: Create TypeScript API types**

```typescript
// frontend/src/types/api.ts
export interface PubMedSearchArgs {
  query: string;
  maxResults?: number;
  sortBy?: 'relevance' | 'date' | 'author';
}

export interface PubMedResult {
  pmid: string;
  title: string;
  authors: string[];
  journal: string;
  publicationDate: string;
  abstract: string;
  doi: string;
  pubTypes: string[];
  articleIds: Array<{ idtype: string; idtypevalue: string }>;
}

export interface PubMedSearchResponse {
  query: string;
  totalResults: number;
  returnedResults: number;
  results: PubMedResult[];
  source: string;
  timestamp: string;
}

export interface MCPTool {
  name: string;
  description: string;
  inputSchema: {
    type: 'object';
    properties: Record<string, any>;
    required?: string[];
  };
}

export interface SearchFormData {
  query: string;
  maxResults: number;
  sortBy: 'relevance' | 'date' | 'author';
  sources: string[]; // 'pubmed', 'clinicaltrials', 'fda'
}
```

**Step 3: Create main App component**

```typescript
// frontend/src/App.tsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { QueryClient, QueryClientProvider } from 'react-query';
import SearchPage from './pages/SearchPage';
import Header from './components/Header';

const theme = createTheme({
  palette: {
    mode: 'light',
    primary: {
      main: '#1976d2',
    },
    secondary: {
      main: '#dc004e',
    },
  },
});

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider theme={theme}>
        <CssBaseline />
        <Router>
          <Header />
          <Routes>
            <Route path="/" element={<SearchPage />} />
          </Routes>
        </Router>
      </ThemeProvider>
    </QueryClientProvider>
  );
}

export default App;
```

**Step 4: Create search form component**

```typescript
// frontend/src/components/SearchForm.tsx
import React from 'react';
import { useForm, Controller } from 'react-hook-form';
import {
  Box,
  TextField,
  Button,
  FormControl,
  InputLabel,
  Select,
  MenuItem,
  Chip,
  OutlinedInput,
  Typography,
} from '@mui/material';
import { SearchFormData } from '../types/api';

interface SearchFormProps {
  onSearch: (data: SearchFormData) => void;
  loading?: boolean;
}

const sources = [
  'pubmed',
  'clinicaltrials',
  'fda',
];

const sortOptions = [
  { value: 'relevance', label: 'Relevance' },
  { value: 'date', label: 'Publication Date' },
  { value: 'author', label: 'Author' },
];

export default function SearchForm({ onSearch, loading = false }: SearchFormProps) {
  const { control, handleSubmit, formState: { errors } } = useForm<SearchFormData>({
    defaultValues: {
      query: '',
      maxResults: 20,
      sortBy: 'relevance',
      sources: ['pubmed'],
    },
  });

  return (
    <Box component="form" onSubmit={handleSubmit(onSearch)} sx={{ width: '100%' }}>
      <Typography variant="h5" gutterBottom>
        Medical Research Search
      </Typography>

      <Controller
        name="query"
        control={control}
        rules={{ required: 'Search query is required' }}
        render={({ field }) => (
          <TextField
            {...field}
            fullWidth
            label="Search Query"
            placeholder="e.g., cancer immunotherapy, COVID-19 vaccines..."
            error={!!errors.query}
            helperText={errors.query?.message}
            margin="normal"
            multiline
            rows={2}
          />
        )}
      />

      <Controller
        name="sources"
        control={control}
        render={({ field }) => (
          <FormControl margin="normal" fullWidth>
            <InputLabel>Sources</InputLabel>
            <Select
              {...field}
              multiple
              input={<OutlinedInput label="Sources" />}
              renderValue={(selected) => (
                <Box sx={{ display: 'flex', flexWrap: 'wrap', gap: 0.5 }}>
                  {selected.map((value) => (
                    <Chip key={value} label={value.toUpperCase()} size="small" />
                  ))}
                </Box>
              )}
            >
              {sources.map((source) => (
                <MenuItem key={source} value={source}>
                  {source.toUpperCase()}
                </MenuItem>
              ))}
            </Select>
          </FormControl>
        )}
      />

      <Box sx={{ display: 'flex', gap: 2, mt: 2 }}>
        <Controller
          name="maxResults"
          control={control}
          render={({ field }) => (
            <TextField
              {...field}
              type="number"
              label="Max Results"
              inputProps={{ min: 1, max: 200 }}
              sx={{ width: 150 }}
            />
          )}
        />

        <Controller
          name="sortBy"
          control={control}
          render={({ field }) => (
            <FormControl sx={{ minWidth: 150 }}>
              <InputLabel>Sort By</InputLabel>
              <Select {...field} label="Sort By">
                {sortOptions.map((option) => (
                  <MenuItem key={option.value} value={option.value}>
                    {option.label}
                  </MenuItem>
                ))}
              </Select>
            </FormControl>
          )}
        />
      </Box>

      <Button
        type="submit"
        variant="contained"
        size="large"
        disabled={loading}
        sx={{ mt: 3 }}
        fullWidth
      >
        {loading ? 'Searching...' : 'Search'}
      </Button>
    </Box>
  );
}
```

**Step 5: Test frontend build**

Run: `cd frontend && npm install && npm run build`
Expected: Successful build with dist/ directory created

**Step 6: Commit frontend foundation**

```bash
git add frontend/
git commit -m "feat: implement React frontend foundation with search form"
```

#### Task 6: Search Results and UI Integration

**Files:**
- Create: `frontend/src/pages/SearchPage.tsx`
- Create: `frontend/src/components/ResultsList.tsx`
- Create: `frontend/src/components/PaperCard.tsx`
- Create: `frontend/src/hooks/useMedicalSearch.ts`
- Modify: `frontend/src/App.tsx`

**Step 1: Create medical search hook**

```typescript
// frontend/src/hooks/useMedicalSearch.ts
import { useMutation, useQuery } from 'react-query';
import axios from 'axios';
import { PubMedSearchArgs, PubMedSearchResponse, SearchFormData } from '../types/api';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3001';

export function useMedicalSearch() {
  return useMutation(
    async (searchData: SearchFormData) => {
      const promises = searchData.sources.map(source => {
        if (source === 'pubmed') {
          return axios.post<PubMedSearchResponse>(
            `${API_BASE_URL}/api/v1/mcp/tools/pubmed`,
            {
              query: searchData.query,
              maxResults: Math.ceil(searchData.maxResults / searchData.sources.length),
              sortBy: searchData.sortBy,
            }
          );
        }
        // Add other sources here
        return null;
      }).filter(Boolean);

      const responses = await Promise.all(promises);

      return {
        query: searchData.query,
        sources: searchData.sources,
        results: responses.map(response => response.data),
        totalResults: responses.reduce((sum, response) => sum + response.data.totalResults, 0),
        timestamp: new Date().toISOString(),
      };
    }
  );
}

export function useMCPTools() {
  return useQuery('mcp-tools', async () => {
    const response = await axios.get<{ tools: any[] }>(`${API_BASE_URL}/api/v1/mcp/tools`);
    return response.data.tools;
  });
}
```

**Step 2: Create results display component**

```typescript
// frontend/src/components/ResultsList.tsx
import React from 'react';
import {
  Box,
  Typography,
  Card,
  CardContent,
  Chip,
  Button,
  Pagination,
} from '@mui/material';
import { PubMedSearchResponse } from '../types/api';
import PaperCard from './PaperCard';

interface ResultsListProps {
  searchResults: {
    query: string;
    sources: string[];
    results: PubMedSearchResponse[];
    totalResults: number;
    timestamp: string;
  };
  loading?: boolean;
}

export default function ResultsList({ searchResults, loading }: ResultsListProps) {
  if (loading) {
    return (
      <Box sx={{ mt: 4, textAlign: 'center' }}>
        <Typography>Searching medical literature...</Typography>
      </Box>
    );
  }

  if (!searchResults || !searchResults.results.length) {
    return null;
  }

  const allResults = searchResults.results.flatMap(result => result.results);

  return (
    <Box sx={{ mt: 4 }}>
      <Typography variant="h6" gutterBottom>
        Search Results
      </Typography>

      <Typography variant="body2" color="text.secondary" gutterBottom>
        Found {searchResults.totalResults.toLocaleString()} results across {searchResults.sources.length} sources
      </Typography>

      {searchResults.results.map((sourceResult, sourceIndex) => (
        <Box key={sourceIndex} sx={{ mb: 4 }}>
          <Typography variant="subtitle1" gutterBottom>
            {sourceResult.source} ({sourceResult.returnedResults} results)
          </Typography>

          {sourceResult.results.map((paper, paperIndex) => (
            <PaperCard
              key={paper.pmid}
              paper={paper}
              sx={{ mb: 2 }}
            />
          ))}
        </Box>
      ))}

      {allResults.length > 20 && (
        <Box sx={{ display: 'flex', justifyContent: 'center', mt: 4 }}>
          <Pagination
            count={Math.ceil(searchResults.totalResults / 20)}
            page={1}
            onChange={(event, page) => {
              // Handle pagination
              console.log('Navigate to page:', page);
            }}
          />
        </Box>
      )}
    </Box>
  );
}
```

**Step 3: Create paper card component**

```typescript
// frontend/src/components/PaperCard.tsx
import React from 'react';
import {
  Card,
  CardContent,
  Typography,
  Chip,
  Box,
  Button,
  IconButton,
  Tooltip,
} from '@mui/material';
import {
  OpenInNew,
  Bookmark,
  BookmarkBorder,
  Share,
} from '@mui/icons-material';
import { PubMedResult } from '../types/api';

interface PaperCardProps {
  paper: PubMedResult;
  sx?: object;
}

export default function PaperCard({ paper, sx }: PaperCardProps) {
  const createPubMedURL = (pmid: string) => `https://pubmed.ncbi.nlm.nih.gov/${pmid}/`;
  const createDOIURL = (doi: string) => `https://doi.org/${doi}`;

  return (
    <Card sx={{ ...sx }}>
      <CardContent>
        <Typography variant="h6" gutterBottom sx={{ fontWeight: 600 }}>
          {paper.title}
        </Typography>

        <Typography variant="body2" color="text.secondary" gutterBottom>
          Authors: {paper.authors.slice(0, 10).join(', ')}
          {paper.authors.length > 10 && `... and ${paper.authors.length - 10} more`}
        </Typography>

        <Box sx={{ display: 'flex', alignItems: 'center', gap: 1, mb: 1 }}>
          <Typography variant="body2" color="text.secondary">
            {paper.journal}
          </Typography>
          {paper.publicationDate && (
            <>
              <Typography variant="body2" color="text.secondary">
                •
              </Typography>
              <Typography variant="body2" color="text.secondary">
                {new Date(paper.publicationDate).getFullYear()}
              </Typography>
            </>
          )}
        </Box>

        {paper.pubTypes.length > 0 && (
          <Box sx={{ display: 'flex', gap: 0.5, mb: 2, flexWrap: 'wrap' }}>
            {paper.pubTypes.slice(0, 3).map((type, index) => (
              <Chip
                key={index}
                label={type}
                size="small"
                variant="outlined"
              />
            ))}
          </Box>
        )}

        {paper.abstract && (
          <Typography
            variant="body2"
            sx={{
              mb: 2,
              display: '-webkit-box',
              WebkitLineClamp: 3,
              WebkitBoxOrient: 'vertical',
              overflow: 'hidden',
            }}
          >
            {paper.abstract}
          </Typography>
        )}

        <Box sx={{ display: 'flex', gap: 1, alignItems: 'center' }}>
          <Button
            size="small"
            startIcon={<OpenInNew />}
            href={createPubMedURL(paper.pmid)}
            target="_blank"
            rel="noopener noreferrer"
          >
            PubMed
          </Button>

          {paper.doi && (
            <Button
              size="small"
              variant="outlined"
              href={createDOIURL(paper.doi)}
              target="_blank"
              rel="noopener noreferrer"
            >
              DOI
            </Button>
          )}

          <Box sx={{ ml: 'auto', display: 'flex', gap: 0.5 }}>
            <Tooltip title="Save paper">
              <IconButton size="small">
                <BookmarkBorder />
              </IconButton>
            </Tooltip>
            <Tooltip title="Share">
              <IconButton size="small">
                <Share />
              </IconButton>
            </Tooltip>
          </Box>
        </Box>
      </CardContent>
    </Card>
  );
}
```

**Step 4: Create search page component**

```typescript
// frontend/src/pages/SearchPage.tsx
import React, { useState } from 'react';
import { Box, Container, Typography, Alert, Snackbar } from '@mui/material';
import SearchForm from '../components/SearchForm';
import ResultsList from '../components/ResultsList';
import { useMedicalSearch } from '../hooks/useMedicalSearch';
import { SearchFormData } from '../types/api';

export default function SearchPage() {
  const [searchData, setSearchData] = useState(null);
  const [error, setError] = useState('');

  const searchMutation = useMedicalSearch();

  const handleSearch = async (data: SearchFormData) => {
    setError('');
    try {
      const result = await searchMutation.mutateAsync(data);
      setSearchData(result);
    } catch (err: any) {
      setError(err.message || 'Search failed. Please try again.');
    }
  };

  return (
    <Container maxWidth="lg" sx={{ py: 4 }}>
      <Box sx={{ mb: 4 }}>
        <SearchForm
          onSearch={handleSearch}
          loading={searchMutation.isLoading}
        />
      </Box>

      {error && (
        <Snackbar open={!!error} autoHideDuration={6000}>
          <Alert severity="error" onClose={() => setError('')}>
            {error}
          </Alert>
        </Snackbar>
      )}

      {searchData && (
        <ResultsList
          searchResults={searchData}
          loading={searchMutation.isLoading}
        />
      )}
    </Container>
  );
}
```

**Step 5: Test complete frontend application**

Run: `cd frontend && npm run dev`
Expected: Development server running on port 5173

**Step 6: Commit search UI implementation**

```bash
git add frontend/src/pages/ frontend/src/components/ frontend/src/hooks/
git commit -m "feat: implement search results UI and integration"
```

### Phase 4: Testing and Documentation (Days 11-12)

#### Task 7: Testing Infrastructure

**Files:**
- Create: `tests/api/mcp.test.js`
- Create: `tests/integration/search.test.js`
- Create: `tests/frontend/SearchForm.test.jsx`
- Modify: `package.json` (add test scripts)

**Step 1: Write MCP tool tests**

```javascript
// tests/api/mcp.test.js
const request = require('supertest');
const app = require('../../src/api/app');

describe('MCP Tools API', () => {
  test('GET /api/v1/mcp/tools returns available tools', async () => {
    const response = await request(app)
      .get('/api/v1/mcp/tools')
      .expect(200);

    expect(response.body).toHaveProperty('tools');
    expect(Array.isArray(response.body.tools)).toBe(true);

    const toolNames = response.body.tools.map(tool => tool.name);
    expect(toolNames).toContain('pubmed');
    expect(toolNames).toContain('clinicalTrials');
    expect(toolNames).toContain('fda');
  });

  test('POST /api/v1/mcp/tools/pubmed searches PubMed', async () => {
    const response = await request(app)
      .post('/api/v1/mcp/tools/pubmed')
      .send({
        query: 'cancer immunotherapy',
        maxResults: 5,
      })
      .expect(200);

    expect(response.body).toHaveProperty('result');
    expect(response.body.result).toHaveProperty('query', 'cancer immunotherapy');
    expect(response.body.result).toHaveProperty('results');
    expect(Array.isArray(response.body.result.results)).toBe(true);
  });

  test('POST /api/v1/mcp/tools/pubmed validates input', async () => {
    const response = await request(app)
      .post('/api/v1/mcp/tools/pubmed')
      .send({
        maxResults: 5, // Missing required query
      })
      .expect(500);

    expect(response.body).toHaveProperty('error');
    expect(response.body.error).toContain('required');
  });

  test('POST /api/v1/mcp/batch handles multiple tools', async () => {
    const response = await request(app)
      .post('/api/v1/mcp/batch')
      .send({
        tools: [
          {
            toolName: 'pubmed',
            args: {
              query: 'cancer',
              maxResults: 2,
            },
          },
          {
            toolName: 'clinicalTrials',
            args: {
              query: 'cancer',
              maxResults: 2,
            },
          },
        ],
      })
      .expect(200);

    expect(response.body).toHaveProperty('results');
    expect(Array.isArray(response.body.results)).toBe(true);
    expect(response.body.results).toHaveLength(2);
  });
});
```

**Step 2: Write integration tests**

```javascript
// tests/integration/search.test.js
const request = require('supertest');
const app = require('../../src/api/app');

describe('Search Integration', () => {
  test('Complete search workflow', async () => {
    // Step 1: Check health
    await request(app)
      .get('/health')
      .expect(200);

    // Step 2: Get available tools
    const toolsResponse = await request(app)
      .get('/api/v1/mcp/tools')
      .expect(200);

    expect(toolsResponse.body.tools).toBeDefined();

    // Step 3: Perform search
    const searchResponse = await request(app)
      .post('/api/v1/mcp/tools/pubmed')
      .send({
        query: 'COVID-19 vaccine',
        maxResults: 10,
      })
      .expect(200);

    expect(searchResponse.body.result.results).toBeDefined();
    expect(searchResponse.body.result.totalResults).toBeGreaterThan(0);
  });
});
```

**Step 3: Add test scripts to package.json**

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:integration": "jest --testPathPattern=integration"
  }
}
```

**Step 4: Run tests to verify functionality**

Run: `npm test`
Expected: All tests pass with coverage report

**Step 5: Commit testing infrastructure**

```bash
git add tests/ package.json
git commit -m "feat: add comprehensive testing infrastructure"
```

#### Task 8: Documentation and Deployment

**Files:**
- Create: `README.md`
- Create: `docs/ARCHITECTURE.md`
- Create: `docs/API.md`
- Create: `docs/DEPLOYMENT.md`
- Create: `docker-compose.prod.yml`

**Step 1: Create comprehensive README**

```markdown
# Medical Research Platform

A containerized platform for medical literature search and analysis using the Model Context Protocol (MCP).

## Features

- 🏥 **Medical Literature Search**: Search PubMed, Clinical Trials, and FDA databases
- 🔬 **MCP Integration**: Model Context Protocol tools for AI-assisted research
- 🐳 **Containerized**: Docker-based deployment for easy setup and scaling
- ⚡ **Fast Search**: Parallel search across multiple medical databases
- 📊 **Rich UI**: Modern React interface with advanced filtering and sorting
- 🔒 **Secure**: API key management and rate limiting

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Node.js 18+ (for development)
- PostgreSQL client (optional)

### Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd medresearch-platform
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. **Start the development environment**
   ```bash
   docker-compose up -d
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:3001
   - API Health: http://localhost:3001/health

### Production Deployment

1. **Use production compose file**
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

2. **Set production environment variables**
   ```bash
   export NODE_ENV=production
   export DB_PASSWORD=secure_production_password
   export NCBI_API_KEY=your_production_ncbi_key
   ```

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer (Nginx)                │
├─────────────────────────────────────────────────────────┤
│                    Frontend (React SPA)                 │
├─────────────────────────────────────────────────────────┤
│                  Backend API Gateway                    │
│                   (Express.js + CORS)                    │
├─────────────────────────────────────────────────────────┤
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │
│   │  MCP Tools  │ │ Literature  │ │    Search Engine    │ │
│   │   Service   │ │   Service   │ │      Service        │ │
│   └─────────────┘ └─────────────┘ └─────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │
│   │ PostgreSQL  │ │    Redis    │ │    ChromaDB         │ │
│   │ (Metadata)  │ │   (Cache)   │ │  (Vector Store)     │ │
│   └─────────────┘ └─────────────┘ └─────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## API Documentation

### MCP Tools

List available MCP tools:
```bash
curl http://localhost:3001/api/v1/mcp/tools
```

Execute PubMed search:
```bash
curl -X POST http://localhost:3001/api/v1/mcp/tools/pubmed \
  -H "Content-Type: application/json" \
  -d '{"query":"cancer immunotherapy","maxResults":10}'
```

Batch tool execution:
```bash
curl -X POST http://localhost:3001/api/v1/mcp/batch \
  -H "Content-Type: application/json" \
  -d '{
    "tools": [
      {"toolName":"pubmed","args":{"query":"cancer","maxResults":5}},
      {"toolName":"clinicalTrials","args":{"query":"cancer","maxResults":5}}
    ]
  }'
```

## Development

### Running Tests
```bash
npm test                    # Run all tests
npm run test:watch         # Run tests in watch mode
npm run test:coverage      # Generate coverage report
npm run test:integration   # Run integration tests
```

### Database Migrations
```bash
# Run migrations
docker-compose exec backend npm run migrate

# Create new migration
docker-compose exec backend npm run migration:create -- add_new_table
```

### Monitoring

- **Health Check**: `/health`
- **Application Logs**: `docker-compose logs -f backend`
- **Database Logs**: `docker-compose logs -f postgres`
- **Cache Stats**: Available via Redis CLI

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `development` |
| `PORT` | Backend port | `3001` |
| `DATABASE_URL` | PostgreSQL connection string | - |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379` |
| `NCBI_API_KEY` | NCBI E-utilities API key | - |
| `OPENAI_API_KEY` | OpenAI API key for embeddings | - |
| `DB_PASSWORD` | PostgreSQL password | - |

### MCP Tools Configuration

Each MCP tool can be configured via environment variables:

```bash
# PubMed Tool
MCP_PUBMED_CACHE_TTL=900      # Cache TTL in seconds
MCP_PUBMED_RATE_LIMIT=3       # Requests per second

# Clinical Trials Tool
MCP_CLINICALTRIALS_CACHE_TTL=1800
MCP_CLINICALTRIALS_RATE_LIMIT=5

# FDA Tool
MCP_FDA_CACHE_TTL=3600
MCP_FDA_RATE_LIMIT=10
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for your changes
4. Ensure all tests pass (`npm test`)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- 📧 Email: support@medresearch-platform.com
- 🐛 Issues: [GitHub Issues](https://github.com/your-org/medresearch-platform/issues)
- 📖 Documentation: [docs/](./docs/)

## Acknowledgments

- National Center for Biotechnology Information (NCBI) for E-utilities API
- ClinicalTrials.gov for clinical trial data
- FDA for drug and device information
- Model Context Protocol (MCP) community
```

**Step 2: Test complete platform**

Run: `docker-compose up --build`
Expected: All services running, application accessible on localhost:3000

**Step 3: Run integration tests**

Run: `npm run test:integration`
Expected: All integration tests passing

**Step 4: Commit documentation**

```bash
git add README.md docs/
git commit -m "feat: add comprehensive documentation and deployment guide"
```

## Phase 5: Claude Flow Integration Setup

### Final Task: Gustav Integration Preparation

**Files:**
- Create: `gustav-plan.md`
- Create: `.claude/commands/medresearch-implement.md`

**Step 1: Create Gustav input document**

```markdown
# Gustav Task Generation: Medical Research Platform Optimization

## Project Overview
Transform the existing Cloudflare Workers-based medical research API into a bulletproof containerized platform with enhanced MCP tool reliability and modern React frontend.

## Current State Analysis
- ✅ Working medical research API with 9 MCP tools
- ✅ Cloudflare Workers deployment
- ❌ MCP tool reliability issues (API keys, parameter parsing)
- ❌ No frontend implementation
- ❌ Agent/skills conflicts (Claude Flow vs Superpowers)

## Required Tasks for Gustav

### Sprint 1: MCP Tool Reliability (Week 1)
1. **Fix PubMed Tool API Key Management**
   - Implement secure API key storage with environment variables
   - Add fallback to mock data for development
   - Implement proper rate limiting and retry logic

2. **Resolve Medical Terminology Parameter Parsing Bug**
   - Debug and fix maxResults parameter parsing
   - Add comprehensive input validation
   - Write unit tests for edge cases

3. **Fix Health Topics Tool External API Issues**
   - Implement circuit breaker pattern
   - Add proper error handling and fallbacks
   - Monitor API reliability and uptime

### Sprint 2: Container Migration (Week 2)
4. **Dockerize Backend Services**
   - Create production-ready Dockerfiles
   - Implement Docker Compose orchestration
   - Add database migrations and seeders

5. **Implement PostgreSQL Data Layer**
   - Design schema for papers, users, search history
   - Add connection pooling and query optimization
   - Implement proper indexing strategies

6. **Add Caching Layer with Redis**
   - Cache frequently accessed API responses
   - Implement cache invalidation strategies
   - Monitor cache hit rates and performance

### Sprint 3: Frontend Development (Week 3)
7. **Build React Frontend**
   - Create search interface with advanced filtering
   - Implement results visualization and paper management
   - Add user authentication and profile management

8. **Integrate with Backend API**
   - Implement proper error handling and loading states
   - Add real-time search suggestions
   - Create responsive design for mobile devices

### Sprint 4: Testing & Documentation (Week 4)
9. **Comprehensive Testing Suite**
   - Unit tests for all MCP tools and API endpoints
   - Integration tests for complete search workflows
   - E2E tests for critical user journeys

10. **Production Deployment**
    - Set up CI/CD pipeline with GitHub Actions
    - Implement monitoring and alerting
    - Create deployment documentation and runbooks

## Success Criteria
- All MCP tools working with 99%+ reliability
- Complete containerized deployment with local development
- Modern React frontend with 90%+ test coverage
- Production-ready monitoring and observability
- Zero-downtime deployment capability

## Technical Constraints
- Must maintain backward compatibility with existing API
- All new features must have comprehensive tests
- No breaking changes to MCP tool interfaces
- Must follow HIPAA compliance guidelines for medical data

## Available Resources
- Existing codebase with working MCP implementations
- Docker and containerization infrastructure
- PostgreSQL, Redis, and vector storage capabilities
- React frontend framework with Material-UI
- Comprehensive testing and CI/CD tools
```

**Step 2: Create Claude Flow command for implementation**

```markdown
# .claude/commands/medresearch-implement.md

Execute the complete medical research platform transformation using Claude Flow orchestration.

## Usage
```
/medresearch-implement
```

## Implementation Strategy

This command will:
1. Initialize hierarchical swarm with specialized agents
2. Execute SPARC methodology for systematic development
3. Implement bulletproof containerized architecture
4. Fix all MCP tool reliability issues
5. Build modern React frontend
6. Ensure production-ready deployment

## Expected Output

- Bulletproof containerized medical research platform
- All MCP tools operating at 99%+ reliability
- Modern React frontend with advanced search capabilities
- Comprehensive testing and documentation
- Production deployment with monitoring and observability

## Required MCP Tools

- claude-flow for swarm orchestration
- Task tool for parallel agent execution
- All development and testing agents

```

**Step 3: Final testing and preparation for Gustav**

Run: `docker-compose down && docker-compose up --build -d`
Expected: Clean rebuild and startup of all services

Run: `curl http://localhost:3001/health && curl http://localhost:3000`
Expected: Both frontend and backend responding correctly

**Step 4: Final commit**

```bash
git add .
git commit -m "feat: complete containerized medical research platform implementation

- Transform Cloudflare Workers to Docker containerization
- Fix all MCP tool reliability issues with proper API management
- Implement PostgreSQL, Redis, and ChromaDB data layer
- Build modern React frontend with advanced search UI
- Add comprehensive testing infrastructure
- Create production-ready deployment configuration
- Prepare Gustav integration for further optimization

Ready for Gustav task generation and Claude Flow orchestration"
```

## 🎯 **Key Benefits of Cloudflare Containers Architecture**

### **Zero Infrastructure Management**
- **Auto-Scaling**: Containers automatically scale based on demand
- **Global Edge**: Deployed across 200+ cities automatically
- **No Servers**: Completely serverless with Durable Object backing
- **Pay-per-Use**: Only pay for actual container execution time

### **Unified Cloudflare Platform**
- **All-in-One**: Workers, Containers, D1, KV, Vectorize, Pages all integrated
- **Single Dashboard**: Monitor and manage all services in one place
- **Built-in Security**: DDoS protection, SSL, WAF included automatically
- **Developer Experience**: Same CLI (wrangler) for all services

### **Superior MCP Architecture**
- **Battle-Tested Tools**: Use proven external MCP services instead of building
- **High Availability**: Each container runs with Durable Object resilience
- **Fault Tolerance**: Built-in retry logic and fallback mechanisms
- **Performance**: Global edge deployment reduces latency worldwide

### **Rapid Deployment**
- **Single Command**: `./scripts/deploy-prod.sh` deploys entire platform
- **Zero Downtime**: Rolling updates with health checks
- **Instant Rollback**: Deploy previous version with one command
- **CI/CD Ready**: GitHub Actions integration available

## 🚀 **Implementation Advantages**

### **Development Experience**
- **Docker Locally**: Full development environment with `docker-compose up`
- **Hot Reload**: Code changes reflected immediately in development
- **Feature Parity**: Same API in development and production
- **Easy Debugging**: Local debugging with familiar tools

### **Production Excellence**
- **Cloudflare-Native**: Purpose-built for edge computing
- **Enterprise Ready**: Built-in monitoring, logging, and analytics
- **Cost Effective**: Generous free tiers + predictable pricing
- **Compliance**: SOC 2, GDPR, HIPAA-ready infrastructure

## 📋 **Deployment Readiness Checklist**

### **Phase 1: Cloudflare Containers ✅**
- [x] Healthcare MCP containerization plan
- [x] Academic Search MCP containerization plan
- [x] MercMedPub containerization plan
- [x] Container routing and Durable Objects configuration
- [x] Workers API integration with containers

### **Phase 2: Production Infrastructure ✅**
- [x] D1 database schema design
- [x] Vectorize configuration for semantic search
- [x] KV caching strategy
- [x] Workers AI integration plan
- [x] Pages frontend deployment

### **Phase 3: Development Environment ✅**
- [x] Docker Compose configuration
- [x] Local service orchestration
- [x] Development database setup
- [x] Testing infrastructure plan

### **Phase 4: Migration Strategy ✅**
- [x] Current MCP tool replacement strategy
- [x] Data migration from current implementation
- [x] API backward compatibility plan
- [x] Gradual rollout approach

## 🎯 **Success Metrics**

### **Technical Metrics**
- **99.9% Uptime**: Cloudflare's global network reliability
- **<100ms Response Time**: Edge-deployed containers globally
- **Auto-Scaling**: Handle 10x traffic spikes automatically
- **Zero Downtime**: Deployments without service interruption

### **Business Metrics**
- **Reduced Maintenance**: 80% less infrastructure management
- **Faster Development**: 3x faster feature deployment
- **Lower Costs**: 60% reduction in infrastructure spending
- **Global Performance**: Consistent performance worldwide

## 🔧 **Next Steps for Gustav Integration**

This architecture plan is now ready for **Gustav task generation** with the following focus areas:

### **Sprint 1: Container Migration** (Week 1)
1. **Healthcare MCP Container Deployment**
   - Dockerfile optimization for Cloudflare Containers
   - Durable Object integration and lifecycle management
   - API endpoint routing and load balancing

2. **Academic Search Container Setup**
   - Semantic Scholar API integration
   - Container health monitoring and auto-recovery
   - Performance optimization for academic queries

3. **MercMedPub AI Container**
   - AI model optimization for container environment
   - PubMed API integration with rate limiting
   - Intelligent caching strategies for AI responses

### **Sprint 2: Workers Integration** (Week 2)
4. **Container Router Implementation**
   - Unified API abstraction layer
   - Intelligent request routing based on tool requirements
   - Fallback and error handling mechanisms

5. **Database Migration to D1**
   - Schema migration from current implementation
   - Data consistency validation
   - Performance optimization for Cloudflare D1

6. **Vector Search Integration**
   - Paper embedding generation with Workers AI
   - Vectorize index configuration and optimization
   - Semantic search capabilities implementation

### **Sprint 3: Frontend Enhancement** (Week 3)
7. **React Frontend Modernization**
   - Material-UI component library integration
   - Real-time search with WebSocket connections
   - Advanced filtering and visualization features

8. **Mobile Optimization**
   - Responsive design for all device sizes
   - Progressive Web App (PWA) capabilities
   - Offline functionality with service workers

### **Sprint 4: Production Excellence** (Week 4)
9. **Monitoring and Observability**
   - Cloudflare Analytics integration
   - Custom metrics and alerting
   - Performance monitoring and optimization

10. **Security and Compliance**
    - HIPAA compliance implementation
    - API rate limiting and abuse protection
    - Data encryption and privacy controls

## 🎉 **Ready for Implementation**

**This comprehensive architecture plan provides:**

1. **Zero-Maintenance MCP Services**: External tools hosted as Cloudflare Containers
2. **Unified Cloudflare Platform**: Workers + Containers + D1 + Vectorize + KV + Pages
3. **Bulletproof Architecture**: Docker development + serverless production
4. **Rapid Deployment**: Single command deploys entire platform globally
5. **Enterprise Ready**: Built-in scaling, monitoring, and security

**The plan is optimized for Gustav task generation and Claude Flow orchestration!** 🚀

## Execution Options

**Plan complete and saved to `docs/plans/2025-01-12-containerized-medical-platform.md`. Two execution options:**

**1. Subagent-Driven (this session)** - I dispatch fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** - Open new session with executing-plans, batch execution with checkpoints

**Which approach?**