## **Visão Geral**

Este sistema automatiza o processo de backup dos bancos de dados MySQL e MongoDB, além de garantir a anonimização periódica dos dados sensíveis dos usuários. O processo é gerido por tarefas agendadas, garantindo que os backups sejam feitos e a anonimização dos dados ocorra de forma automática e sem intervenção manual.

### **Tecnologias Utilizadas**

* **Node.js**: Ambiente de execução para agendamento e execução das tarefas.
* **Cron Jobs**: Utilizado para agendar as tarefas recorrentes.
* **MySQL e MongoDB**: Bancos de dados sendo feitos backup.
* **AWS S3**: Armazenamento em nuvem utilizado para hospedar os backups.

---

## **Tarefas Agendadas**

O sistema utiliza a biblioteca `node-cron` para agendar tarefas recorrentes. Essas tarefas incluem backups do MySQL, backups do MongoDB e a anonimização dos dados. Cada tarefa é executada em intervalos diferentes, proporcionando flexibilidade de acordo com as necessidades de dados.

### **Agenda das Tarefas de Backup**

1. **Backup do MySQL**
   Executa a cada 6 horas:

   ```js
   cron.schedule("0 */6 * * *", async () => {
     console.log("Iniciando backup do MySQL...");
     await backupMySQL();
     console.log("Backup do MySQL finalizado.");
   });
   ```

   O backup do MySQL é realizado a cada 6 horas. Isso é útil para bancos de dados que exigem backups frequentes devido a mudanças constantes ou dados importantes.

2. **Backup do MongoDB**
   Executa a cada 1 hora:

   ```js
   cron.schedule("0 * * * *", async () => {
     console.log("Iniciando backup do MongoDB...");
     await backupMongoDB();
     console.log("Backup do MongoDB finalizado.");
   });
   ```

   O backup do MongoDB é feito a cada hora, garantindo que os dados do MongoDB sejam capturados com mais frequência.

3. **Tarefa de Anonimização**
   Executa a cada 5 horas:

   ```js
   cron.schedule("0 */5 * * *", async () => {
     console.log("Iniciando anonimização...");
     await forceAnonymizeAll();
     console.log("Anonimização finalizada.");
   });
   ```

   Esta tarefa executa a anonimização dos dados a cada 5 horas, protegendo assim os dados sensíveis dos usuários.

---

## **Estratégia de Armazenamento de Backup**

### **Backup na Nuvem (AWS S3)**

Em vez de armazenar os backups em um servidor local ou hardware on-premises, estamos utilizando o **AWS S3** para armazenar todos os backups dos bancos de dados.

### **Processo de Armazenamento de Backup**

1. **Backup do MySQL**
   O backup do MySQL é gerado e, em seguida, carregado para um bucket do AWS S3:

   ```js
   const AWS = require('aws-sdk');
   const s3 = new AWS.S3();
   const fs = require('fs');

   async function backupMySQL() {
     const backupFile = 'mysql_backup.sql';
     

    
     const params = {
       Bucket: 'nome-do-bucket',
       Key: `db_backups/mysql/${Date.now()}_mysql_backup.sql`,
       Body: fs.createReadStream(backupFile),
     };
     
     await s3.upload(params).promise();
     console.log('Backup do MySQL carregado para o S3.');
   }
   ```

2. **Backup do MongoDB**
   Da mesma forma, o backup do MongoDB é gerado e carregado para o S3:

   ```js
   async function backupMongoDB() {
     const backupFile = 'mongodb_backup.gz';
    
     const params = {
       Bucket: 'nome-do-bucket',
       Key: `db_backups/mongodb/${Date.now()}_mongodb_backup.gz`,
       Body: fs.createReadStream(backupFile),
     };
     
     await s3.upload(params).promise();
     console.log('Backup do MongoDB carregado para o S3.');
   }
   ```

### **Retenção de Backup e Limpeza**

O AWS S3 permite configurar políticas de ciclo de vida que podem excluir backups antigos após um período definido. Isso pode ser configurado para garantir que você não fique sem espaço de armazenamento e que apenas os backups mais recentes sejam mantidos.

---

## **Anonimização de Dados**

O sistema anonimiza periodicamente todos os dados pessoais sensíveis. Isso garante que, mesmo se um backup for comprometido, as informações estarão protegidas.

A tarefa de anonimização é agendada para ser executada a cada 5 horas:

```js
cron.schedule("0 */5 * * *", async () => {
  console.log("Iniciando anonimização...");
  await forceAnonymizeAll();
  console.log("Anonimização finalizada.");
});
```

**Processo de Anonimização:**

* Todos os dados pessoalmente identificáveis (PII) são substituídos ou mascarados.
* Isso inclui nomes de usuários, endereços de e-mail, senhas e outros campos sensíveis nos bancos de dados MySQL e MongoDB.

---

## **Arquivos do Sistema**

### **backup.service.js**

Este arquivo é responsável por executar o backup dos bancos de dados MySQL e MongoDB, utilizando comandos de linha de comando (`mysqldump` para MySQL e `mongodump` para MongoDB).

```js
const { exec } = require("child_process");
const path = require("path");
const fs = require("fs");

const backupDir = path.resolve(__dirname, process.env.BACKUP_DIR);


function ensureBackupDir() {
  if (!fs.existsSync(backupDir)) {
    fs.mkdirSync(backupDir, { recursive: true });
  }
}

async function backupMySQL() {
  ensureBackupDir();
  const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
  const backupFile = path.join(backupDir, `backup-${timestamp}.sql`);
  const dumpCommand = `mysqldump -h ${process.env.DB_HOST} -u ${process.env.DB_USER} -p${process.env.DB_PASSWORD} ${process.env.DB_NAME}`;
  return new Promise((resolve, reject) => {
    exec(dumpCommand, (error, stdout) => {
      if (error) {
        console.error(`Falha no backup do MySQL: ${error.message}`);
        reject(error);
        return;
      }
      fs.writeFileSync(backupFile, stdout);
      console.log(`Backup do MySQL feito em ${backupFile}`);
      resolve();
    });
  });
}

async function backupMongoDB() {
  ensureBackupDir();
  const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
  const backupPath = path.join(backupDir, `mongo-backup-${timestamp}`);
  const dumpCommand = `mongodump --host ${process.env.MONGODB_HOST} --port ${process.env.MONGODB_PORT} --db ${process.env.MONGODB_NAME} --out ${backupPath}`;
  return new Promise((resolve, reject) => {
    exec(dumpCommand, (error, stdout, stderr) => {
      if (error) {
        console.error(`Falha no backup do MongoDB: ${error.message}`);
        reject(error);
        return;
      }
      console.log(`Backup do MongoDB feito em ${backupPath}`);
      resolve();
    });
  });
}

module.exports = { backupMySQL, backupMongoDB };
```

### **user.controller.js**

Este arquivo contém a lógica para desativar usuários e anonimizar seus dados no banco SQL.

```js
deactivateUser = (req, res) => {
  let { user } = req;
  anonymizeService
    .anonymizeUserInSQL(user.id)
    .then(() => {
      res.status(200).send();
    })
.catch((err) => {
  console.log(err);
  res.status(500).send();
});
};

````

### **anonymize.service.js**

Este arquivo contém a lógica de anonimização dos dados dos usuários, tanto no MySQL quanto no MongoDB.

```js
const { User } = require("../models");
const deletedUser = require("../models/mongodb/deletedUser.model.js");

class anonymizeService {
  async anonymizeUserInSQL(userId) {
    await deletedUser.create({ userId });
    const user = await User.findOne({ where: { id: userId } });
    if (user) {
      await user.update({
        name: null,
        email: null,
        password: null,
        active: false,
      });
    }
  }
  forceAnonymizeAll = async () => {
    try {
      const deletedUsers = await deletedUser.find({});
      for (const entry of deletedUsers) {
        const user = await User.findOne({ where: { id: entry.userId } });
        if (user) {
          await user.update({
            name: null,
            email: null,
            password: null,
            active: false,
          });
        }
      }
    } catch (err) {
      console.log(err);
      return {
        success: false,
        message: "Ocorreu um erro ao anonimizar os usuários.",
      };
    }
  };
}

module.exports = new anonymizeService();
````
