# Job-Image: Jeder Factory-Job läuft in einem eigenen Container aus diesem Image.
# Enthält Claude Code, GitHub CLI, git, Node und einen Chromium für Screenshots/E2E-Tests,
# dazu Docker und die Supabase-CLI für echte Datenbanktests (`factory-db`, nur mit Sysbox-Laufzeit).
FROM mcr.microsoft.com/playwright:v1.65.1-noble

ARG SUPABASE_CLI_VERSION=3.0.0
ARG NPM_VERSION=12.2.0

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update -qq \
 && apt-get install -y -qq --no-install-recommends git jq curl ca-certificates gnupg sudo procps iptables \
 && install -m 0755 -d /etc/apt/keyrings \
 && curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg -o /etc/apt/keyrings/githubcli.gpg \
 && chmod go+r /etc/apt/keyrings/githubcli.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list \
 && curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc \
 && chmod a+r /etc/apt/keyrings/docker.asc \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list \
 && apt-get update -qq && apt-get install -y -qq gh docker-ce docker-ce-cli containerd.io \
 && curl -fsSL -o /tmp/supabase.deb "https://github.com/supabase/cli/releases/download/v${SUPABASE_CLI_VERSION}/supabase_${SUPABASE_CLI_VERSION}_linux_amd64.deb" \
 && apt-get install -y -qq /tmp/supabase.deb && rm /tmp/supabase.deb \
 && rm -rf /var/lib/apt/lists/*

# npm und Playwright auf denselben Stand wie in den Projekten
RUN npm install -g "npm@${NPM_VERSION}" playwright@1.65.1 && npm cache clean --force
ENV NODE_PATH=/usr/lib/node_modules

# Docker im Job: pwuser darf nur das Start-Skript als root ausführen und den Daemon über die Gruppe nutzen
COPY image/sbin/factory-dockerd /usr/local/sbin/factory-dockerd
RUN chmod 0755 /usr/local/sbin/factory-dockerd \
 && usermod -aG docker pwuser \
 && echo "pwuser ALL=(root) NOPASSWD: /usr/local/sbin/factory-dockerd" > /etc/sudoers.d/factory-dockerd \
 && chmod 0440 /etc/sudoers.d/factory-dockerd

# Factory-Werkzeuge, Playbook und Workflow
COPY image/bin/ /usr/local/bin/
COPY image/entrypoint.sh /factory/entrypoint.sh
COPY image/preview.sh /factory/preview.sh
COPY image/improve.sh /factory/improve.sh
COPY playbooks/factory.md /factory/playbook.md
COPY playbooks/improve.md /factory/improve.md
COPY workflows/ /factory/workflows/
RUN chmod +x /usr/local/bin/factory-* /factory/entrypoint.sh /factory/preview.sh /factory/improve.sh

# Claude Code als normaler Nutzer installieren (offizieller Installer)
USER pwuser
ENV HOME=/home/pwuser
RUN curl -fsSL https://claude.ai/install.sh | bash
# Python-Projekte: uv (verwaltet Python-Versionen und Pakete selbst)
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH=/home/pwuser/.local/bin:$PATH
# Matt Pococks Skills (github.com/mattpocock/skills, MIT-Lizenz), fester Stand für reproduzierbare Läufe.
# Aktualisieren: Commit-Hash ändern und das Image neu bauen (factory-rollout).
ARG MATT_SKILLS_REF=d65391149dbb5fe76478e76fa8d5122b2aa5a70e
RUN git clone -q https://github.com/mattpocock/skills /tmp/mps \
 && git -C /tmp/mps checkout -q "$MATT_SKILLS_REF" \
 && mkdir -p /home/pwuser/.claude/skills \
 && for d in /tmp/mps/skills/engineering/*/ /tmp/mps/skills/productivity/*/ /tmp/mps/skills/misc/*/; do cp -r "$d" /home/pwuser/.claude/skills/; done \
 && cp /tmp/mps/LICENSE /home/pwuser/.claude/skills/LICENSE-mattpocock-skills \
 && rm -rf /tmp/mps

WORKDIR /work
ENTRYPOINT ["/factory/entrypoint.sh"]
