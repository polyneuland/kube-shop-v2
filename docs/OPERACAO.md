# Manual de operação: KubeShop na AWS

Este manual descreve como reproduzir, operar e desativar o ambiente do KubeShop na AWS. Todas as mudanças são feitas pelas pipelines do GitHub Actions. Nenhuma alteração deve ser feita manualmente nos servidores.

## 1. Visão geral

| Componente | Onde fica | Função |
|---|---|---|
| VM app (`kubeshop-<ambiente>-instance-app`) | Subnet pública | Frontend (Nginx + React) e API. Também é o bastion SSH |
| VM banco (`kubeshop-<ambiente>-instance-banco`) | Subnet privada, sem IP público | MongoDB, com os dados no disco `kubeshop-<ambiente>-ebs-banco` |
| NAT Gateway | Subnet pública | Saída para a internet da subnet privada |
| Bucket S3 (`TF_STATE_BUCKET`) | AWS | Terraform State (`kubeshop/<ambiente>/`) e backups (`backups/kubeshop/<ambiente>/`) |
| GHCR | GitHub | Imagens `kubeshop-frontend` e `kubeshop-api` |

| Pipeline | Arquivo | Função |
|---|---|---|
| Deploy KubeShop | `.github/workflows/deploy.yml` | Planeja, cria, atualiza ou destrói a infraestrutura e configura as VMs |
| Build das imagens | `.github/workflows/build-images.yml` | Constrói e publica as imagens com uma versão X.Y.Z |
| Backup e restauração | `.github/workflows/backup-restore.yml` | Gera backups no S3 ou restaura um backup |

## 2. Pré-requisitos (configuração única)

Para reproduzir o ambiente em outra conta ou repositório:

1. **Bucket S3 do state:** criar um bucket privado, com versionamento ativado, criptografia SSE-S3 e bloqueio de acesso público, na região `us-east-1`.
2. **Usuário IAM da pipeline:** criar um usuário sem acesso ao console, com a política `AmazonEC2FullAccess` e uma política em linha com `s3:ListBucket` no bucket e `s3:GetObject`, `s3:PutObject` e `s3:DeleteObject` em `bucket/*`. Gerar uma chave de acesso.
3. **Par de chaves SSH exclusivo:** `ssh-keygen -t ed25519 -C "pm04-pipeline" -f ~/.ssh/pm04_pipeline`.
4. **Secrets do repositório** (Settings → Secrets and variables → Actions):

| Secret | Conteúdo |
|---|---|
| `AWS_ACCESS_KEY_ID` | ID da chave de acesso do usuário IAM |
| `AWS_SECRET_ACCESS_KEY` | Chave de acesso secreta |
| `SSH_PRIVATE_KEY` | Conteúdo da chave privada SSH |
| `MONGO_ROOT_PASSWORD` | Senha do administrador do MongoDB |
| `MONGO_APP_PASSWORD` | Senha do usuário da aplicação no MongoDB |

5. **Variables do repositório:**

| Variable | Conteúdo |
|---|---|
| `TF_STATE_BUCKET` | Nome do bucket do state |
| `SSH_PUBLIC_KEY` | Conteúdo da chave pública SSH |

6. **GitHub Actions** habilitado no repositório.
7. **Imagens publicadas:** executar a pipeline "Build das imagens" com uma versão (ex.: `1.0.0`). As imagens devem estar com visibilidade pública no GHCR.

## 3. Parâmetros da pipeline Deploy KubeShop

| Parâmetro | Valores | Efeito |
|---|---|---|
| `environment` | dev, homolog, prod | Ambiente e state utilizados |
| `action` | plan, apply, destroy | Só planejar, criar/atualizar ou destruir |
| `instance_type` | t3.micro, t3.small | Tamanho das VMs |
| `update_os` | marcado/desmarcado | Aplica as atualizações do sistema operacional |
| `extra_packages` | ex.: `jq, tree` | Pacotes adicionais, separados por vírgula |
| `docker_tag` | ex.: `1.0.1` | Versão das imagens da aplicação |

## 4. Rotinas

### 4.1. Implantação (criar o ambiente)

1. Actions → **Deploy KubeShop** → Run workflow, com `action = apply` e os demais parâmetros.
2. Ao final, conferir:
   - no passo "Aplicação do plano": `Apply complete!` e o IP em `vm_app_public_ip`;
   - no passo "Executar o Ansible": `PLAY RECAP` com `failed=0`.
3. Acessar a loja em `http://<vm_app_public_ip>`.

Recomendação: executar antes com `action = plan` para revisar as mudanças.

### 4.2. Atualização

| O que atualizar | Como |
|---|---|
| Nova versão da aplicação | Executar "Build das imagens" com a nova versão e depois "Deploy KubeShop" com o novo `docker_tag` |
| Tamanho das VMs | "Deploy KubeShop" com outro `instance_type`. As VMs são alteradas no lugar, com uma breve interrupção, e o IP público da VM app muda |
| Sistema operacional | "Deploy KubeShop" com `update_os` marcado |
| Pacotes | "Deploy KubeShop" com os pacotes em `extra_packages` |

Executar novamente com os mesmos parâmetros não altera nada (`No changes` e `changed=0`).

### 4.3. Verificação de saúde

| Verificação | Endereço ou local | Resultado esperado |
|---|---|---|
| Loja de ponta a ponta | `http://<ip>/api/health/ready` | HTTP 200 |
| Versão em execução | `http://<ip>/api/info` | A versão do `docker_tag` |
| Pedidos gravados | `http://<ip>/api/orders` | Lista de pedidos |
| Verificação automática | Tarefa "Verificar se a loja está funcionando" no log do Ansible | `ok` |

### 4.4. Logs

- **Pipelines:** aba Actions → execução → job. A pesquisa ("Search logs") com `Plan:`, `Apply complete` ou `PLAY RECAP` leva direto aos resultados.
- **Contêineres** (diagnóstico, somente leitura), com a chave privada local:

```bash
# VM app
ssh -i ~/.ssh/pm04_pipeline ubuntu@<ip_app>
docker ps
docker logs api
docker logs frontend

# VM banco (passando pela VM app)
ssh -i ~/.ssh/pm04_pipeline -J ubuntu@<ip_app> ubuntu@<ip_privado_banco>
docker logs mongodb
cat /var/log/kubeshop-backup.log
```

Qualquer correção deve ser feita pelo código e aplicada pela pipeline, nunca diretamente no servidor.

### 4.5. Backup

- **Automático:** a VM banco gera uma cópia todos os dias às 3h em `/data/mongo/backups`, mantendo os últimos 7 dias.
- **Sob demanda, no S3:** Actions → **Backup e restauração** → `operation = backup`. A cópia é enviada para `backups/kubeshop/<ambiente>/` no bucket e sobrevive à destruição do ambiente.

Recomendação: gerar um backup no S3 antes de qualquer `destroy`.

### 4.6. Restauração

1. O ambiente deve estar criado (rotina 4.1).
2. Actions → **Backup e restauração** → `operation = restore` e `backup_file = latest` (cópia mais recente) ou o nome de uma cópia específica (ex.: `kubeshop-20261128-120419.archive.gz`).
3. Conferir os dados em `http://<ip>/api/orders`.

A restauração substitui os dados atuais do banco pelos da cópia.

### 4.7. Desativação

1. Gerar um backup no S3 (rotina 4.5), se os dados precisarem ser mantidos.
2. Actions → **Deploy KubeShop** → `action = destroy`, com o mesmo `environment`.
3. Conferir `Apply complete! Resources: 0 added, 0 changed, 17 destroyed`.

**Recursos que continuam existindo após o destroy:**
- o bucket S3, com o state e os backups (custo desprezível);
- as imagens no GHCR (sem custo);
- o usuário IAM e a chave de acesso.

**Encerramento definitivo do projeto:** apagar os backups e o bucket, desativar e excluir a chave de acesso do usuário IAM e remover os Secrets do repositório.

## 5. Custos

O NAT Gateway, as VMs, os IPs públicos e os discos são cobrados por hora enquanto existirem (cerca de US$ 59/mês se ficarem ligados o tempo todo). **Destruir o ambiente ao final de cada uso.**

## 6. Solução de problemas

| Sintoma | Causa provável | Ação |
|---|---|---|
| Falha em "Conferir a formatação" | Arquivo `.tf` não formatado | Executar `terraform fmt terraform` localmente e enviar de novo |
| "Invalid workflow file" logo após o push | Erro de escrita no YAML da pipeline | Abrir a execução e corrigir a linha indicada |
| Ansible com `unreachable` | VM ainda iniciando ou chave SSH incorreta | Executar novamente. Se persistir, conferir o Secret `SSH_PRIVATE_KEY` |
| "Verificar se a loja está funcionando" falhou | Contêiner com erro ou banco indisponível | Consultar os logs dos contêineres (rotina 4.4) |
| Backup e restauração: "O ambiente não está criado" | Ambiente destruído | Executar a implantação antes |
| Erro de lock do state | Outra execução em andamento | Aguardar a outra execução terminar |