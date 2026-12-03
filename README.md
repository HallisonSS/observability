# observability

# Monitoramento Distribuído (Grafana + Prometheus + Loki + Alloy)

Servidor **exclusivo de monitoramento** que centraliza métricas, logs e alertas de toda a infraestrutura (home lab, mini PC, notebooks e VPS), com a comunicação entre os hosts feita pelo túnel **WireGuard (`wg0`)**.

O **Promtail** (descontinuado) foi substituído pelo **Grafana Alloy**, que coleta logs (Docker e journald) e envia ao Loki.

---

## Sumário

- [Arquitetura](#arquitetura)
- [Componentes](#componentes)
- [Plano de endereçamento (wg0)](#plano-de-endereçamento-wg0)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Quick start](#quick-start)
- [Configuração](#configuração)
- [Volumes e nomes](#volumes-e-nomes)
- [Portas e firewall](#portas-e-firewall)
- [Adicionar um novo host](#adicionar-um-novo-host)
- [Operação](#operação)
- [Backup e restore](#backup-e-restore)
- [Solução de problemas](#solução-de-problemas)
- [Checklist de segurança](#checklist-de-segurança)

---

## Arquitetura

```
┌──────────────────────────────────────────────┐
│ Servidor de monitoramento      wg0: 10.8.0.1 │
│                                              │
│  Grafana :3000                               │
│  Prometheus :9090  ──scrape──┐               │
│  Loki :3100  ◄──────push─────┼───────┐       │
│  Alertmanager :9093          │       │       │
│  node_exporter :9100         │       │       │
└──────────────────────────────┼───────┼───────┘
                               │       │
                 túnel WireGuard (wg0, 10.8.0.0/24)
                               │       │
       ┌───────────────────────┴───────┴───────────┐
       │ Demais hosts (VPS, mini PC, notebooks)    │
       │ wg0: 10.8.0.x                             │
       │                                           │
       │  node_exporter :9100   (Prometheus puxa)  │
       │  Alloy :12345          (envia logs ao Loki)│
       └───────────────────────────────────────────┘
```

| Dado | Direção | Mecanismo |
|------|---------|-----------|
| Métricas | **pull** | Prometheus → `node_exporter` de cada host (`10.8.0.x:9100`) |
| Logs | **push** | Alloy → Loki (`10.8.0.1:3100`) |
| Alertas | interno | Prometheus → Alertmanager |
| Dashboards | consulta | Grafana → Prometheus e Loki |

## Componentes

| Serviço | Imagem | Função |
|---------|--------|--------|
| Grafana | `grafana/grafana:11.3.0` | Dashboards e explore |
| Prometheus | `prom/prometheus:v2.54.1` | Métricas e regras de alerta |
| Loki | `grafana/loki:2.9.6` | Armazenamento de logs |
| Alertmanager | `prom/alertmanager:v0.27.0` | Roteamento de alertas |
| node_exporter | `prom/node-exporter:v1.8.2` | Métricas do host (CPU, RAM, disco, uptime) |
| Alloy (agentes) | `grafana/alloy:v1.5.1` | Coleta de logs Docker e journald |

> Todas as versões são fixadas. Não use `latest`.

## Plano de endereçamento (wg0)

Ajuste conforme o seu `wg0.conf`.

| Host | IP wg0 | Papel |
|------|--------|-------|
| monitor | `10.8.0.1` | Servidor de monitoramento |
| vps | `10.8.0.2` | Hub WireGuard / agente |
| minipc | `10.8.0.3` | Agente |
| notebook-1 | `10.8.0.4` | Agente |
| notebook-2 | `10.8.0.5` | Agente |

## Estrutura do repositório

```
.
├── README.md
├── observability/                  # servidor de monitoramento
│   ├── docker-compose.yml
│   ├── .env.example
│   └── observation/
│       ├── prometheus/
│       │   ├── prometheus.yml
│       │   └── alerts.yml
│       ├── loki/
│       │   └── config.yaml
│       └── alertmanager/
│           └── alertmanager.yml
└── agent/                       # copiado para cada host monitorado
    ├── docker-compose.yml
    └── alloy/
        └── config.alloy
```

Somente **arquivos de configuração** são bind mounts (`:ro`). Os **dados** ficam em volumes nomeados.

## Quick start

### Pré-requisitos

- Docker e Docker Compose v2
- WireGuard ativo (`wg0`) em todos os hosts, com o servidor de monitoramento acessível em `10.8.0.1`
- `ip_forward` habilitado no hub, se os peers se comunicam via VPS (`net.ipv4.ip_forward=1`)

### 1. Servidor de monitoramento

```bash
cd monitoring
cp .env.example .env
# edite .env e defina GF_SECURITY_ADMIN_PASSWORD
docker compose up -d
docker compose ps
```

### 2. Cada host monitorado

```bash
cd agent
# em docker-compose.yml, troque 10.8.0.X pelo IP wg0 deste host
docker compose up -d
```

### 3. Verificar

| Teste | Comando / URL |
|-------|---------------|
| Alvos do Prometheus | `http://10.8.0.1:9090/targets` (todos `UP`) |
| Loki pronto | `curl http://10.8.0.1:3100/ready` |
| Grafana | `http://<ip-do-servidor>:3000` |
| Logs chegando | Grafana → Explore → Loki → `{host="minipc"}` |

## Configuração

### `.env` (servidor de monitoramento)

```env
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=troque-esta-senha
```

Nunca versione o `.env`. Mantenha apenas o `.env.example`.

### `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  - job_name: node
    static_configs:
      - targets: ['10.8.0.1:9100']
        labels: { host: monitor }
      - targets: ['10.8.0.2:9100']
        labels: { host: vps }
      - targets: ['10.8.0.3:9100']
        labels: { host: minipc }

  - job_name: alloy
    static_configs:
      - targets: ['10.8.0.2:12345', '10.8.0.3:12345']
```

### `alerts.yml` (exemplo)

```yaml
groups:
  - name: basico
    rules:
      - alert: HostDown
        expr: up{job="node"} == 0
        for: 2m
        labels: { severity: critical }
        annotations:
          summary: "Host {{ $labels.host }} fora do ar"

      - alert: DiscoQuaseCheio
        expr: (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes) < 0.10
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: "Menos de 10% livre em {{ $labels.host }} ({{ $labels.mountpoint }})"
```

### Agente: `alloy/config.alloy`

```
loki.write "default" {
  endpoint {
    url = "http://10.8.0.1:3100/loki/api/v1/push"
  }
  external_labels = { host = constants.hostname }
}

// Logs dos containers Docker
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = []
  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.docker.containers.targets
  relabel_rules = discovery.relabel.containers.rules
  forward_to    = [loki.write.default.receiver]
}

// Logs do systemd (journal)
loki.source.journal "systemd" {
  forward_to = [loki.write.default.receiver]
  labels     = { job = "systemd-journal" }
}
```

### Grafana: data sources

Em **Connections → Data sources**:

| Nome | Tipo | URL |
|------|------|-----|
| Prometheus | Prometheus | `http://prometheus:9090` |
| Loki | Loki | `http://loki:3100` |

(O Grafana acessa os dois pelo nome do serviço na rede Docker `monitoring`.)

## Volumes e nomes

| Recurso | Nome | Conteúdo |
|---------|------|----------|
| Projeto Compose | `monitoring` | |
| Rede | `monitoring` | Rede interna dos serviços |
| Volume | `mon_grafana_data` | Dashboards, usuários, data sources |
| Volume | `mon_prometheus_data` | TSDB (retenção de 30 dias) |
| Volume | `mon_loki_data` | Chunks e índices de logs |
| Volume | `mon_alertmanager_data` | Silences e estado |
| Volume (agente) | `agent_alloy_data` | Posições de leitura e WAL |

Containers: `mon-grafana`, `mon-prometheus`, `mon-loki`, `mon-alertmanager`, `mon-node-exporter`, `agent-alloy`, `agent-node-exporter`.

No `loki/config.yaml`, mantenha os caminhos dentro de `/loki` (ex.: `path_prefix: /loki`, `chunks_directory: /loki/chunks`).

## Portas e firewall

| Porta | Serviço | Publicação | Quem acessa |
|-------|---------|------------|-------------|
| 3000 | Grafana | LAN (ou wg0 / proxy reverso) | Você |
| 9090 | Prometheus | `10.8.0.1` | Grafana, você via VPN |
| 3100 | Loki | `10.8.0.1` | Alloy dos hosts |
| 9093 | Alertmanager | `10.8.0.1` | Prometheus |
| 9100 | node_exporter | IP wg0 de cada host | Prometheus |
| 12345 | Alloy (UI/métricas) | IP wg0 de cada host | Prometheus |

Exemplo com `ufw` (no servidor de monitoramento):

```bash
sudo ufw allow in on wg0 to any port 3100 proto tcp
sudo ufw allow in on wg0 to any port 9090 proto tcp
sudo ufw allow 3000/tcp   # restrinja à sua LAN se possível
```

Nos agentes, libere `9100` e `12345` apenas em `wg0`.

> **Ordem de boot:** como as portas são publicadas em `10.8.0.1`, o `wg0` precisa estar ativo antes do Docker. Crie um override do systemd:
>
> ```bash
> sudo systemctl edit docker
> ```
> ```ini
> [Unit]
> After=wg-quick@wg0.service
> Wants=wg-quick@wg0.service
> ```

## Adicionar um novo host

1. Crie o peer no WireGuard e atribua um IP (ex.: `10.8.0.6`).
2. Copie a pasta `agent/` para o host e ajuste `10.8.0.X` no `docker-compose.yml`.
3. `docker compose up -d`.
4. Adicione o alvo em `prometheus.yml` (jobs `node` e `alloy`).
5. Recarregue o Prometheus:
   ```bash
   docker compose kill -s HUP prometheus
   ```
6. Confirme em `/targets` e em Explore → Loki.

## Operação

```bash
# status
docker compose ps

# logs de um serviço
docker compose logs -f loki

# atualizar uma imagem (altere a tag no compose antes)
docker compose pull && docker compose up -d

# validar configs
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker compose exec prometheus promtool check rules /etc/prometheus/alerts.yml
```

## Backup e restore

Backup de um volume:

```bash
docker run --rm -v mon_grafana_data:/data -v "$(pwd)":/backup alpine \
  tar czf /backup/grafana_data.tgz -C /data .
```

Restore:

```bash
docker run --rm -v mon_grafana_data:/data -v "$(pwd)":/backup alpine \
  sh -c "cd /data && tar xzf /backup/grafana_data.tgz"
```

Prioridade de backup: `mon_grafana_data` (dashboards) e as configs em `observability/`. Métricas e logs são regeneráveis.

## Solução de problemas

| Sintoma | Causa provável | Ação |
|---------|----------------|------|
| Container não sobe com `bind: cannot assign requested address` | `wg0` ainda não ativo | Override do systemd (seção Portas) |
| Alvo `DOWN` no Prometheus | Firewall, `AllowedIPs` ou IP errado | `curl http://10.8.0.x:9100/metrics` a partir do monitor |
| Sem logs no Loki | Alloy sem acesso ao socket ou à rede | `docker logs agent-alloy`; teste `curl http://10.8.0.1:3100/ready` |
| Loki: `permission denied` | Bind mount com dono errado | Use o volume nomeado (`mon_loki_data`) |
| Peers não se enxergam | Hub sem forward | `net.ipv4.ip_forward=1` e regras de `PostUp` |
| Loki rejeita logs antigos | `reject_old_samples` | Ajuste `limits_config` no Loki |

## Checklist de segurança

- [ ] Senha do Grafana definida no `.env` e `.env` fora do Git
- [ ] Loki, Prometheus e Alertmanager publicados somente no `wg0`
- [ ] node_exporter e Alloy escutando somente no IP do `wg0`
- [ ] Imagens com versão fixada
- [ ] Grafana atrás de proxy reverso com HTTPS, se exposto fora da LAN
- [ ] Docker socket montado como `:ro` apenas no Alloy
- [ ] Backup periódico de `mon_grafana_data`

## Referências

- [Grafana Alloy](https://grafana.com/docs/alloy/latest/)
- [Loki](https://grafana.com/docs/loki/latest/)
- [Prometheus](https://prometheus.io/docs/)
- [WireGuard](https://www.wireguard.com/)
