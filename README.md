# 🧠 MatchInvest - Projeto Linux, Docker e Node — *Sistema de Logs e Anonimização de Dados*

## 📘 Descrição Geral
Este projeto implementa uma infraestrutura completa em ambiente **Linux (Debian Server)**, utilizando **Docker, Node.js e Shell Script**, com foco em **coleta de logs de aplicação** e **anonimização de dados sensíveis**.  
A solução integra diferentes camadas do sistema operacional e aplicação, simulando o funcionamento de um ambiente corporativo de produção, com processos automatizados e seguros.

---

## 🎥 Link do vídeo
- https://youtu.be/jbR5-vvsZtQ

---

## 🧩 Estrutura e Componentes

### **1️⃣ Servidor Linux com Docker e NGINX**
- Sistema operacional utilizado: **Debian 12 (Bookworm)**  
- Ferramentas instaladas:
  ```bash
  apt update
  apt install -y docker.io nginx nodejs npm
  ```
- O servidor possui **acesso à internet configurado** e o **NGINX** instalado (utilizado para simulação de servidor web).

---

### **2️⃣ Banco de Dados SQLite dentro de um Container Docker**
Foi criado um contêiner com o **SQLite3** utilizando o comando:
```bash
docker run -it --name sqlite   -v /opt/sqlite-data:/db   keinos/sqlite3
```

- O volume externo `/opt/sqlite-data` é montado para garantir **persistência dos dados**.  
- O banco criado chama-se `users.db` e contém a tabela:
  ```sql
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    cpf TEXT,
    rg TEXT,
    email TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
  );
  ```
- A tabela armazena os registros de usuários que são inseridos via API Node.js.

---

### **3️⃣ API Node.js com Endpoints de Usuários e Logs**
Local da aplicação: `/opt/os-api/server.js`

#### 📌 Endpoint 1 – Inserção de Usuários
```http
POST /api/users
```
- Recebe: `name`, `cpf`, `rg`, `email`  
- Insere o registro no banco SQLite.  
- Exemplo de requisição:
  ```bash
  curl -X POST http://127.0.0.1:3000/api/users   -H "Content-Type: application/json"   -d '{"name":"Kayky","cpf":"12345678901","rg":"1234567","email":"Kayky@example.com"}'
  ```

#### 📌 Endpoint 2 – Registro de Logs
```http
POST /api/logs
```
- Recebe logs de **acesso** e **operação** e grava em `/var/log/xpapp/`
  - `xp_access.log` → logs de login e ações de usuário  
  - `xp_ops.log` → logs de operações da aplicação  
- Exemplo:
  ```bash
  curl -s -X POST http://127.0.0.1:3000/api/logs     -H "Content-Type: application/json"     -d '{"type":"access","message":"login realizado","meta":{"user":"Kayky"}}'
  ```

📄 Exemplo de log gerado:
```json
{"ts":"2025-10-13T12:19:45.102Z","type":"access","message":"login realizado","meta":{"user":"Kayky"}}
```

---

### **4️⃣ Script de Anonimização**
Arquivo: `/usr/local/bin/anonymize_users.sh`

#### 🧰 Função:
- Remove ou substitui dados pessoais (PII) no banco SQLite (`name`, `cpf`, `rg`, `email`).
- Gera logs em `/var/log/anonymize-users.log`
- Executa automaticamente via **cron** a cada 5 minutos.

#### 📜 Criação do Cronjob:
```bash
cat > /etc/cron.d/anonymize-users <<'EOF'
*/5 * * * * anonymizer /usr/local/bin/anonymize_users.sh >/dev/null 2>&1
EOF
```

#### 📄 Exemplo de log:
```
2025-10-13T14:42:10-03:00 [OK] Anonimização aplicada
```

---

### **5️⃣ Usuários e Permissões**

#### 👤 Usuário `logger`
- Responsável por gravar os logs de acesso e operação.
- Dono do diretório `/var/log/xpapp/`

#### 👤 Usuário `anonymizer`
- Responsável por executar o script de anonimização.
- Membro do grupo `dbwriters`, com permissão para escrever no banco.

#### 🗂️ Estrutura de diretórios e permissões:
```
/opt/sqlite-data/            → Banco de dados (permite escrita)
/var/log/xpapp/              → Diretório dos logs da aplicação
/var/log/anonymize-users.log → Log do script
```

```bash
chown -R anonymizer:dbwriters /opt/sqlite-data
chmod 2775 /opt/sqlite-data
chmod 664 /opt/sqlite-data/users.db

chown -R logger:logger /var/log/xpapp
chmod 750 /var/log/xpapp
```

---

### **6️⃣ Segurança e Boas Práticas**
- A API Node roda em porta local `3000` (não exposta externamente).
- O contêiner SQLite usa volume persistente.
- Os usuários possuem permissões restritas (seguindo princípio de menor privilégio).
- Logs e anonimização automatizados garantem **compliance de LGPD**.

---

## 📊 Estrutura Final

```
/opt/
 ├── os-api/
 │   ├── server.js
 │   └── README.md
 ├── sqlite-data/
 │   └── users.db
/usr/local/bin/
 └── anonymize_users.sh
/var/log/
 ├── xpapp/
 │   ├── xp_access.log
 │   └── xp_ops.log
 └── anonymize-users.log
/etc/cron.d/
 └── anonymize-users
```

---

## ✅ Testes de Validação

```bash
# Inserir usuário
curl -X POST http://127.0.0.1:3000/api/users  -H "Content-Type: application/json"  -d '{"name":"Kayky","cpf":"11111111111","rg":"222222","email":"teste@teste.com"}'

# Inserir log de acesso
curl -X POST http://127.0.0.1:3000/api/logs  -H "Content-Type: application/json"  -d '{"type":"access","message":"login realizado","meta":{"user":"Kayky"}}'

# Visualizar logs
tail -n 3 /var/log/xpapp/xp_access.log
tail -n 3 /var/log/anonymize-users.log
```

---

## 🧾 Créditos e Autoria
**Aluno:** Enzo Luiz Goulart
**RM:** 99666

**Aluno:** Gustavo Henrique Santos Bonfim
**RM:** 98864

**Aluno:** Kayky Paschoal Ribeiro
**RM:** 99929

**Aluno:** Lucas Yuji Farias Umada
**RM:** 99757

**Aluno:** Natan Eguchi dos Santos
**RM:** 98720

**Turma:** 3ESR - Engenharia de Software

**Instituição:** FIAP

**Data:** Outubro / 2025  
