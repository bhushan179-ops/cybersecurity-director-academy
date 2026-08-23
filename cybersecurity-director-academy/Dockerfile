FROM node:24-bookworm-slim

RUN npm install -g npm@latest --no-fund --no-audit \
    && npm install -g openclaw@latest --allow-scripts=openclaw

WORKDIR /workspace
COPY . /workspace

ENV NODE_ENV=production
ENV OPENCLAW_GATEWAY_PORT=10000
ENV OPENCLAW_STATE_DIR=/data/.openclaw
ENV OPENCLAW_WORKSPACE_DIR=/data/workspace

RUN mkdir -p /data/.openclaw /data/workspace \
    && cp -R /workspace/knowledge /data/workspace/knowledge \
    && cp -R /workspace/scenarios /data/workspace/scenarios

EXPOSE 10000

CMD ["sh", "-lc", "openclaw gateway --bind lan --port ${OPENCLAW_GATEWAY_PORT:-10000} --allow-unconfigured"]
