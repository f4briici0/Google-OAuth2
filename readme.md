🔐 INTEGRAÇÃO SIMPLES COM OAUTH2 DO GOOGLE
========================================

Este projeto apresenta uma integração básica de **Login com Google (OAuth2)** utilizando **Spring Boot** e **Spring Security**.  
🎯 O objetivo é fornecer um exemplo simples, claro e didático para estudos de autenticação social em aplicações Java.

---

🚀 TECNOLOGIAS UTILIZADAS
------------------------

- ☕ Java 17 ou superior
- 🌱 Spring Boot
- 🔐 Spring Security
- 🔑 OAuth2 Client
- 🌍 Google OAuth2
- 📦 Maven

---

✨ FUNCIONALIDADES
-----------------

- 🔐 Autenticação de usuários via conta Google
- 🔄 Integração OAuth2 com Spring Security
- 👤 Recuperação de dados básicos do usuário:
    - 📧 Email
    - 📝 Nome
    - 🖼️ Foto de perfil
- 🛡️ Proteção de rotas que exigem autenticação

---
⚙️ CONFIGURAÇÃO DO OAUTH2 GOOGLE
--------------------------------

### 1️⃣ Criar credenciais no Google Cloud

- 🌐 Acesse o Google Cloud Console:  
  https://console.cloud.google.com
- 📁 Crie um novo projeto
- 🔐 Ative o serviço **Google Identity / OAuth2**
- 🆔 Crie um **OAuth Client ID**
- 🖥️ Tipo da aplicação: **Web Application**
- 🔁 Configure a Redirect URI:

### 2️⃣ Criar arquivo `.env`
Crie um arquivo chamado **.env** na raiz do projeto com o conteúdo abaixo:
```
CLIENT_ID=seu_client_id_google
CLIENT_SECRET=seu_client_secret_google
```
❗❗ **Lembre-se de adicionar o arquivo `.env` ao `.gitignore` para evitar o versionamento e a exposição de dados sensíveis.**
📦 Este projeto utiliza a biblioteca `spring-dotenv` para carregar variáveis de ambiente a partir do arquivo `.env`.

### 3️⃣ Configuração no `application.yml`

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${CLIENT_ID}
            client-secret: ${CLIENT_SECRET}
            scope:
              - email
              - profile