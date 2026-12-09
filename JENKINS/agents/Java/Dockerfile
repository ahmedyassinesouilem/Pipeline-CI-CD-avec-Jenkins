cat > JENKINS/agents/Java/Dockerfile << 'EOF'
FROM jenkins/inbound-agent:jdk21
USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends maven git curl ca-certificates && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
USER jenkins
EOF