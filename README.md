# MCP Trading Agents

A sophisticated multi-agent trading system built on the Model Context Protocol (MCP), featuring autonomous Trader and Researcher agents with real-time market analysis and portfolio management capabilities.

## Overview

This project implements a distributed trading floor architecture where specialized AI agents collaborate to analyze markets, execute trades, and manage portfolios. The system leverages MCP servers for data integration, SQLite for state persistence, and provides comprehensive monitoring through interactive dashboards.

**Project Timeline:** November 2024 - January 2025

## Features

### Multi-Agent Architecture
- **Trader Agent**: Executes trading strategies based on market analysis and portfolio state
- **Researcher Agent**: Conducts market research, analyzes trends, and provides trading insights
- **Prompt Engineering**: Carefully crafted agent instructions for optimal decision-making
- **Intelligent Scheduling**: Coordinated agent execution for seamless operation

### Market Data Integration
- **Polygon Market Data**: Real-time and historical market data via MCP integration
- **Brave Search Integration**: Web-based market research and sentiment analysis
- **mcp-server-fetch**: Resilient data fetching with fallback mechanisms
- **Price Lookups**: Live market price queries for informed trading decisions

### State Management
- **SQLite/libSQL Database**: Persistent storage for account and portfolio state
- **MCP Tools Exposure**: Database operations accessible via MCP protocol
- **Balance Tracking**: Real-time account balance monitoring
- **Trade History**: Complete trade execution records
- **Audit Logs**: Trace-ID based transaction audit trail for compliance and debugging

### Monitoring & Alerts
- **Gradio Dashboards**: Interactive web-based monitoring interface
- **Plotly Charts**: Rich visualizations for portfolio performance and market trends
- **Pushover Integration**: Real-time mobile alerts via MCP server
- **Live Monitoring**: Continuous system health and performance tracking

## Architecture

```
┌─────────────────────────────────────────────────┐
│           MCP Trading Floor                      │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌──────────────┐         ┌──────────────┐     │
│  │    Trader    │◄───────►│  Researcher  │     │
│  │    Agent     │         │    Agent     │     │
│  └──────┬───────┘         └───────┬──────┘     │
│         │                         │             │
│         └─────────┬───────────────┘             │
│                   │                             │
│         ┌─────────▼─────────┐                   │
│         │   MCP Protocol    │                   │
│         └─────────┬─────────┘                   │
│                   │                             │
│    ┌──────────────┼──────────────┐              │
│    │              │              │              │
│    ▼              ▼              ▼              │
│ ┌──────┐   ┌──────────┐   ┌──────────┐         │
│ │SQLite│   │ Polygon  │   │  Brave   │         │
│ │ /DB  │   │  Market  │   │  Search  │         │
│ └──┬───┘   └──────────┘   └──────────┘         │
│    │                                            │
│    └──────────────┬─────────────────────┐       │
│                   │                     │       │
│                   ▼                     ▼       │
│            ┌────────────┐        ┌──────────┐   │
│            │   Gradio   │        │ Pushover │   │
│            │ Dashboard  │        │  Alerts  │   │
│            └────────────┘        └──────────┘   │
└─────────────────────────────────────────────────┘
```

## Key Components

### Database Schema
- **Accounts**: User account information and balances
- **Portfolio**: Current holdings and positions
- **Trades**: Execution records with timestamps
- **Audit Logs**: Trace-ID based activity logs

### MCP Tools
- `get_balance`: Retrieve current account balance
- `get_portfolio`: View current positions
- `execute_trade`: Place buy/sell orders
- `get_trade_history`: Query past trades
- `get_audit_log`: Access trace-ID logs

## Technology Stack

- **MCP (Model Context Protocol)**: Agent communication framework
- **SQLite/libSQL**: Lightweight database engine
- **Polygon API**: Financial market data
- **Brave Search API**: Web search and research
- **Gradio**: Dashboard UI framework
- **Plotly**: Data visualization
- **Pushover**: Mobile notification service

## Benefits

- **Autonomous Trading**: AI-driven decision making with human oversight
- **Real-time Insights**: Live market data and research integration
- **Full Auditability**: Complete trace-ID based transaction logs
- **Resilient Architecture**: Fallback mechanisms for data fetching
- **Interactive Monitoring**: Visual dashboards with mobile alerts
- **Scalable Design**: MCP protocol enables easy agent expansion

## Use Cases

- Algorithmic trading strategy development
- Market research automation
- Portfolio management and rebalancing
- Trading system backtesting
- Real-time market monitoring
- Compliance and audit trail generation

## Future Enhancements

- Additional specialized agents (Risk Manager, Compliance Officer)
- Machine learning model integration for predictive analytics
- Multi-exchange support
- Advanced order types (stop-loss, trailing stops)
- Backtesting framework with historical data
- WebSocket support for real-time streaming data

---

*Built with the Model Context Protocol for extensible, maintainable agent systems.*
