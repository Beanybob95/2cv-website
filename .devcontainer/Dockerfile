FROM python:3.14-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
  git \
  ca-certificates \
  nodejs \
  npm \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

COPY requirements.txt .
RUN pip install -r requirements.txt