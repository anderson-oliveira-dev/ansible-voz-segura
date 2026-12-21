# Voz Segura — Infraestrutura (Ansible)

Provisionamento e deploy automatizado da aplicação **Voz Segura** em VPS com Docker Compose.

> Aplicação: [anderson-oliveira-dev/voz-segura](https://github.com/anderson-oliveira-dev/voz-segura)

---

## O que este repositório faz

| Playbook | Quando rodar | O que faz |
|---|---|---|
| `provision.yml` | **Uma vez** no VPS zerado | Instala Docker + Compose, clona a aplicação, copia configuração de produção e sobe os containers |
| `deploy.yml` | **A cada push** na `main` da aplicação | `git pull`, `composer install`, `npm install` + `npm run build`, `migrate`, recacheia config/rotas/views, ajusta permissões |

---

## Estrutura

```
.
├── ansible.cfg                 # Configuração do Ansible
├── inventory.ini               # Hosts (NÃO commitado — copie de inventory.ini.example)
├── inventory.ini.example       # Modelo do inventory
├── provision.yml               # Playbook de provisionamento (uma vez)
├── deploy.yml                  # Playbook de deploy (a cada push)
└── files/
    ├── .env.prod               # Segredos de produção (NÃO commitado)
    ├── .env.prod.example       # Modelo do .env
    ├── docker-compose.prod.yml # Compose de produção
    └── Dockerfile.prod         # Dockerfile de produção (PHP-FPM + Node 20)
```

---

## Pré-requisitos

### 1. No control node (sua máquina)

- **Ansible 2.15+**
- Collection `community.docker`:

  ```bash
  ansible-galaxy collection install community.docker
  ```

- Acesso SSH ao VPS como `root` (ou usuário com `sudo`)

### 2. No VPS (uma vez, antes do primeiro provision)

O `provision.yml` clona o repositório da aplicação via **Deploy Key**. Ela precisa existir antes do primeiro provision:

```bash
ssh root@SEU_IP

# Gerar a chave (se ainda não existe)
ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519 -N ""

# Mostrar a chave pública
cat /root/.ssh/id_ed25519.pub
```

No GitHub, em `anderson-oliveira-dev/voz-segura`:

1. **Settings → Deploy keys → Add deploy key**
2. Cole a chave pública
3. Deixe **"Allow write access" DESMARCADO** (read-only)
4. Salve

> ⚠️ Sem esse passo, o `provision.yml` falha no `git clone` com `Permission denied (publickey)`.

---

## Configuração

### 1. Criar `inventory.ini`

```bash
cp inventory.ini.example inventory.ini
```

Edite e preencha:

```ini
[vps]
vps ansible_host=SEU_IP ansible_user=root
```

### 2. Criar `files/.env.prod`

```bash
cp files/.env.prod.example files/.env.prod
```

Edite e preencha **obrigatoriamente**:

| Variável | Como gerar/definir |
|---|---|
| `APP_URL` | IP do VPS ou domínio (ex.: `http://111.22.3.444`) |
| `APP_KEY` | No local: `php artisan key:generate --show` → cole o `base64:...` |
| `ADMIN_PASSWORD` | `openssl rand -base64 24` — senha do Basic Auth do painel |
| `DB_PASSWORD` | Outra senha forte, **diferente** de `ADMIN_PASSWORD` |

> 🔒 O `.env.prod` **nunca** vai para o Git. Apenas `.env.prod.example` é versionado.

---

## Uso

### Provisionar (uma vez, no VPS zerado)

```bash
ansible-playbook provision.yml
```

O que acontece:

1. Instala Docker CE + Docker Compose plugin
2. Clona o repositório da aplicação em `/opt/laravel-app`
3. Copia `.env`, `docker-compose.yml` e `Dockerfile.prod`
4. Sobe os containers (`docker compose up -d --build`) e aguarda `wait: yes` até todos os healthchecks ficarem verdes

> Depois do provision, `vendor/`, `node_modules/` e as tabelas do banco **ainda não existem**. Rode o `deploy.yml` em seguida para completar o bootstrap.

### Deploy (a cada push)

```bash
ansible-playbook deploy.yml
```

O que acontece:

1. `git pull` no repositório da aplicação
2. `docker compose up -d --build` (reconstrói imagem se necessário) com `wait: yes`
3. `composer install --no-dev --optimize-autoloader`
4. `npm install --no-audit --no-fund` + `npm run build` (Vite)
5. `php artisan migrate --force`
6. `php artisan optimize:clear` + recacheia `config`, `route`, `view`
7. `chown -R www-data:www-data storage bootstrap/cache`

### Deploy contínuo (opcional)

Para rodar `deploy.yml` automaticamente a cada push, configure um workflow no GitHub Actions no repositório da aplicação (ou use um webhook para chamar o playbook em um runner). Não está automatizado neste repositório.

---

## Arquitetura de produção

```
internet → nginx (porta 80) → php-fpm (9000) → mysql (3306, interno)
```

- **`nginx`** é o único serviço exposto publicamente (porta 80). Em produção o Vite **não** roda como dev server — o `npm run build` gera `public/build/` estático, servido pelo nginx.
- **`mysql`** não expõe porta para o host — acessível apenas pela rede interna Docker `voz-segura-network`.
- **`php-fpm`** é runtime Laravel + Node 20 (para o Vite buildar dentro do container). O código entra via volume `.:/var/www/html`, não pela imagem.
- **`SESSION_DRIVER=array`** — nenhum cookie de sessão é emitido (requisito de anonimato).
- **Painel admin** protegido por HTTP Basic Auth (middleware `admin.basic`).

### ⚠️ HTTPS — TODO prioritário

O `APP_URL` está em `http://`. **Antes de divulgar o sistema publicamente**, configure um domínio + Let's Encrypt (Certbot) ou Cloudflare Tunnel. Sem HTTPS, o `Authorization: Basic` do painel admin trafega em base64 legível na rede. Registre como bloqueador para uso público real.

---

## Troubleshooting

| Erro | Causa provável | Correção |
|---|---|---|
| `Permission denied (publickey)` no `git clone` | Deploy Key não configurada no VPS/GitHub | Refaça o passo "No VPS" acima |
| `service "php" refers to undefined network` | `docker-compose.yml` desatualizado no VPS | Rode `provision.yml` novamente (sobrescreve) |
| `route:cache` falha com `Uses Closure` | `routes/web.php` tem closure | Troque por `Route::get('/{any}', [SpaController::class, 'index'])` |
| `502 Bad Gateway` | `fastcgi_pass` errado no nginx | Deve ser `app:9000`, não `php:9000` |
| `SQLSTATE[HY000] [2002] Connection refused` | `mysql` ainda inicializando | Aguarde `healthy` (`docker compose ps`) — o provision já espera via `wait: yes` |
| Página em branco / sem assets | `public/build/` vazio (deploy não rodou) | Rode `deploy.yml` ou `docker compose exec app npm run build` |
| `No such service: php` no deploy | `php_service: php` no `deploy.yml` | Troque por `php_service: app` |
| `composer install` falha com `vendor/` vazio | `provision.yml` não roda composer | Rode `deploy.yml` — é o deploy que instala `vendor/` |
| Prompt nativo de Basic Auth ao errar senha | Middleware devolve `WWW-Authenticate` em resposta JSON | No `AdminBasicAuth`, retorne JSON sem `WWW-Authenticate` quando `$request->expectsJson()` |

---

## Segurança

- `.env.prod` nunca vai para o Git (contém `APP_KEY` e senhas)
- `inventory.ini` nunca vai para o Git (contém IP e usuário SSH do servidor)
- `mysql` não é exposto externamente
- Painel admin protegido por HTTP Basic Auth
- `SESSION_DRIVER=array` — sessões stateless, sem cookies
- `APP_DEBUG=false` e `LOG_LEVEL=warning` em produção (não vaza stack trace)