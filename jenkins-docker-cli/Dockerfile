
FROM jenkins/jenkins:lts-jdk21

USER root

# Docker CLI
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker

# Docker Compose
RUN mkdir -p /usr/local/lib/docker/cli-plugins

COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-compose /usr/local/lib/docker/cli-plugins/docker-compose

RUN chmod +x /usr/local/bin/docker /usr/local/lib/docker/cli-plugins/docker-compose

# Trivy security scanner
COPY --from=aquasec/trivy:0.77.0 /usr/local/bin/trivy /usr/local/bin/trivy

RUN chmod +x /usr/local/bin/trivy

USER jenkins
