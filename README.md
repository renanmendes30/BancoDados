# 🚀 Node-RED + MySQL (Clever Cloud) + API HTTP

Este projeto demonstra um fluxo simples no **Node-RED** para:

- Receber dados em formato CSV (ex: MQTT ou entrada manual)
- Converter os dados em campos estruturados
- Inserir os dados em um banco MySQL (Clever Cloud)
- Realizar consultas SQL (SELECT)
- Criar uma API HTTP no Node-RED
- Consumir uma API pública externa

---

# 📌 Estrutura do Projeto

O fluxo foi dividido em 4 partes:

1. Inserção de dados no MySQL  
2. Consulta de dados no MySQL  
3. Criação de API HTTP  
4. Consumo de API externa  

---

# 🧩 1. Inserção de dados no MySQL

## 🔹 Objetivo
Receber dados como:

10,20,30

e salvar na tabela `leituras`.

---

## 🔹 Fluxo

inject → csv → function → mysql

---

## 🔹 Function (INSERT)

```javascript
msg.topic = `
  INSERT INTO leituras (sensor1, sensor2, sensor3, hora)
  VALUES (:sensor1, :sensor2, :sensor3, NOW())
`;
return msg;
```

---

# 🗄️ Estrutura da Tabela

```sql
CREATE TABLE leituras (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sensor1 FLOAT,
    sensor2 FLOAT,
    sensor3 FLOAT,
    hora DATETIME
);
```

---

# 🔎 2. Consulta de dados (SELECT)

```javascript
msg.topic = "SELECT * FROM leituras WHERE sensor1 > 1";
return msg;
```

---

# 🌐 3. Criando uma API

Endpoint:

GET /dados

```javascript
msg.payload = {
    status: "ok",
    mensagem: "Minha primeira API no Node-RED",
    temperatura: 25.4
};
return msg;
```

---

# 🔥 API REAL COM MYSQL

```javascript
msg.topic = "SELECT * FROM leituras ORDER BY hora DESC LIMIT 10";
return msg;
```

---

# 🌍 4. API externa

https://viacep.com.br/ws/01001000/json/

---

# ☁️ MySQL (Clever Cloud)

DB_HOST=
DB_PORT=3306
DB_NAME=
DB_USER=
DB_PASSWORD=

---

# 🔄 MQTT

mqtt in → csv → function → mysql

---

# 🚀 Tecnologias

- Node-RED  
- MySQL  
- Clever Cloud  
- MQTT  
- HTTP  
