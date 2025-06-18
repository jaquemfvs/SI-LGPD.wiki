# 🔐 Sistema de Alerta de Vazamento de Dados

Este sistema é responsável por restaurar um backup `.sql` e enviar e-mails de aviso de segurança para todos os usuários encontrados no banco de dados restaurado.

---

## ⚙️ Requisitos

- **Node.js v20 ou superior**
- **MySQL** instalado com serviço rodando
- **Acesso à internet** (necessário para envio dos e-mails)
- Conta de e-mail configurada via **OAuth2**:
  - `CLIENT_ID`
  - `CLIENT_SECRET`
  - `REFRESH_TOKEN`

---

## 🛠️ Configuração

1. **Copie o arquivo `.env.example`** localizado na raiz da pasta do sistema de segurança e renomeie para `.env`.

2. **Edite o `.env`** com as informações corretas do banco de dados e das credenciais de envio de e-mail via OAuth2.

   Exemplo das variáveis esperadas:

   ```env
   DB_NAME=db
   DB_USER=exampleuser
   DB_PASSWORD=examplepassword
   DB_HOST=localhost
   DB_DIALECT=mysql

   CLIENT_ID=your_client_id
   CLIENT_SECRET=your_cliente_secret
   REFRESH_TOKEN=your_refresh_token
   GMAIL_ADDRESS=your_gmail_address
   ```

3. **Copie o arquivo `mysql-config.conf.example`** localizado na raiz da pasta do sistema de segurança e renomeie para `mysql-config.conf`.

4. **Edite o `mysql-config.conf`** com as informações corretas do banco de dados.

   Exemplo do arquivo de configuração:
   ```conf
   [client]
   user=your_user
   password=your_password
   host=your_host
   database=your_database_name
   ```
 
## ▶️ Execução
Para iniciar o processo:
- Coloque um .sql dentro da pasta db_backups.

- Execute o arquivo .bat fornecido na pasta do sistema.

O script irá:
- Restaurar o backup em um banco de dados temporário

- Buscar todos os usuários com e-mail válido

- Enviar um e-mail de aviso de segurança para cada usuário encontrado

## 📝 Observações
- O modelo do email pode ser alterado no método `triggerBreachNotificationEmail` no arquvio `notify-breach.js`

## 📁 Estrutura do código
- notify-breach.js = arquivo de execução principal, que restaura o banco e utiliza chama o serviço de emails
- email.services.js = arquivo de serviço responsável por fazer a conexão para pegar credenciais de oauth2 e enviar emails