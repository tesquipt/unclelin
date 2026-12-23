# unclelin

English | 简体中文

A clean, self-hosted ChatGPT web interface based on the OpenAI API.

简洁的自托管 ChatGPT 网页客户端。

## About

This is a maintained deployment of a lightweight ChatGPT frontend.  
I use it for personal and small-team experiments with OpenAI-compatible APIs.

Focus areas:
- Simple deployment
- Support for custom API endpoints
- Local-first privacy

## Features

- Clean web UI for ChatGPT-style conversations
- Works with OpenAI API or compatible endpoints
- Environment-based configuration
- Docker / Vercel / Netlify deploy support

## Quick Start

```bash
# Install dependencies
pnpm install

# Configure
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# Run locally
pnpm dev
