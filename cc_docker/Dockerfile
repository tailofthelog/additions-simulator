# Use the official Node.js 22 LTS image as base (Debian-based for apt-get)
FROM node:25-bookworm-slim@sha256:e49fd70491eb042270f974167c874d6245287263ffc16422fcf93b3c150409d8

# Install system dependencies and shell tools
RUN apt-get update && apt-get install -y \
    git bash curl python3 python3-pip \
    && rm -rf /var/lib/apt/lists/*

# Install Claude Code CLI globally
RUN npm install -g @anthropic-ai/claude-code@2.1.126

# Create a non-root user
RUN useradd -m -s /bin/bash cc_sandbox
WORKDIR /home/cc_sandbox
USER cc_sandbox

# Set the default command to start an interactive session
CMD ["claude"]
