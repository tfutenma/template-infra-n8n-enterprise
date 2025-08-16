# n8n Enterprise Setup

Configuração do n8n em modo enterprise com arquitetura distribuída usando Docker Compose.

## Arquitetura

Este projeto implementa o n8n em uma arquitetura escalável com os seguintes componentes:

- **n8n Editor**: Interface principal do n8n (porta 5678)
- **n8n Workers**: Processamento de workflows em background
- **n8n Webhooks**: Servidor dedicado para webhooks (porta 5677)
- **PostgreSQL**: Banco de dados principal com suporte a pgvector
- **Redis**: Cache e gerenciamento de filas

## Pré-requisitos

- Docker e Docker Compose instalados
- Mínimo 4GB de RAM disponível
- Portas 5432, 5676, 5677, 5678 e 6379 livres

## Instalação

1. Clone este repositório:
```bash
git clone <seu-repositorio>
cd n8n-enterprise
```

2. Crie o arquivo `.env` com as configurações necessárias:
```bash
# Configurações do n8n
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=senha_segura

# Banco de dados
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=postgres
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=postgres
DB_POSTGRESDB_PASSWORD=postgres

# Redis
QUEUE_BULL_REDIS_HOST=redis
QUEUE_BULL_REDIS_PORT=6379

# Modo de execução
EXECUTIONS_MODE=queue
QUEUE_HEALTH_CHECK_ACTIVE=true

# Configurações de webhook
WEBHOOK_URL=http://localhost:5677/
N8N_EDITOR_BASE_URL=http://localhost:5678/
```

3. Inicie os serviços:
```bash
make deploy
```

Ou manualmente:
```bash
docker compose up -d
```

## Uso

### Acessar o n8n

Após a inicialização, acesse:
- **Editor n8n**: http://localhost:5678
- **Webhooks**: http://localhost:5677

### Comandos úteis

```bash
# Iniciar todos os serviços
docker compose up -d

# Parar todos os serviços
docker compose down

# Reiniciar com volumes limpos
make deploy

# Ver logs
docker compose logs -f

# Ver logs de um serviço específico
docker compose logs -f n8n-editor
```

## Estrutura de Diretórios

```
n8n-enterprise/
├── docker-compose.yml    # Configuração dos serviços
├── Makefile              # Comandos de automação
├── .env                  # Variáveis de ambiente (criar)
├── n8n-data/            # Dados persistentes do n8n
├── postgres-data/       # Dados do PostgreSQL
└── redis-data/          # Dados do Redis
```

## Configurações Avançadas

### Escalar Workers

Para adicionar mais workers, você pode escalar o serviço:

```bash
docker compose up -d --scale n8n-workers=3
```

### Backup e Restauração

#### Backup do Banco de Dados
```bash
docker exec postgres-n8n pg_dump -U postgres n8n > backup.sql
```

#### Restaurar Banco de Dados
```bash
docker exec -i postgres-n8n psql -U postgres n8n < backup.sql
```

### Monitoramento

Os serviços podem ser monitorados através de:

```bash
# Status dos containers
docker compose ps

# Uso de recursos
docker stats

# Verificar saúde do Redis
docker exec redis-n8n redis-cli ping
```

## Variáveis de Ambiente

### Essenciais

| Variável | Descrição | Valor Padrão |
|----------|-----------|--------------|
| `DB_TYPE` | Tipo de banco de dados | `postgresdb` |
| `DB_POSTGRESDB_HOST` | Host do PostgreSQL | `postgres` |
| `DB_POSTGRESDB_DATABASE` | Nome do banco | `n8n` |
| `EXECUTIONS_MODE` | Modo de execução | `queue` |
| `QUEUE_BULL_REDIS_HOST` | Host do Redis | `redis` |

### Segurança

| Variável | Descrição |
|----------|-----------|
| `N8N_BASIC_AUTH_ACTIVE` | Ativar autenticação básica |
| `N8N_BASIC_AUTH_USER` | Usuário para autenticação |
| `N8N_BASIC_AUTH_PASSWORD` | Senha para autenticação |
| `N8N_ENCRYPTION_KEY` | Chave para criptografia de dados sensíveis |

## Solução de Problemas

### Serviços não iniciam

1. Verifique se as portas estão livres:
```bash
netstat -an | grep -E "5678|5677|5676|5432|6379"
```

2. Verifique os logs:
```bash
docker compose logs
```

### Erro de conexão com banco de dados

Verifique se o PostgreSQL está rodando:
```bash
docker compose ps postgres
docker compose logs postgres
```

### Workers não processam tarefas

Verifique a conexão com o Redis:
```bash
docker exec redis-n8n redis-cli ping
```

## Performance

### Recomendações

- **PostgreSQL**: Mínimo 2GB de RAM
- **Redis**: Mínimo 512MB de RAM
- **n8n Workers**: 1GB por worker
- **Disco**: SSD recomendado para melhor performance

### Otimizações

Para ambientes de produção, considere:

1. Configurar limites de recursos no docker-compose.yml
2. Usar volumes externos para dados persistentes
3. Implementar backup automático
4. Configurar monitoramento com Prometheus/Grafana

## Segurança

### Boas Práticas

1. **Sempre** altere as senhas padrão
2. Use HTTPS em produção
3. Configure firewall para restringir acesso
4. Mantenha os containers atualizados
5. Use secrets do Docker para senhas sensíveis

### Exemplo de configuração segura

```yaml
# docker-compose.override.yml
services:
  n8n-editor:
    environment:
      - N8N_PROTOCOL=https
      - N8N_SSL_CERT=/certs/cert.pem
      - N8N_SSL_KEY=/certs/key.pem
```

## Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## Licença

Este projeto está sob a licença do n8n. Consulte [n8n License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) para mais detalhes.

## Suporte

Para suporte e documentação oficial do n8n:
- [Documentação n8n](https://docs.n8n.io/)
- [Fórum da Comunidade](https://community.n8n.io/)
- [GitHub n8n](https://github.com/n8n-io/n8n)

## Recursos Adicionais

- [Guia de Workflows](https://docs.n8n.io/workflows/)
- [Integrações Disponíveis](https://n8n.io/integrations)
- [API Documentation](https://docs.n8n.io/api/)