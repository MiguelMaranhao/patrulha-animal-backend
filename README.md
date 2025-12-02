# 🛡️ Patrulha Animal - API Server

Bem-vindo ao repositório do Back-end do **Patrulha Animal**. Esta API RESTful foi desenvolvida para servir como o "cérebro" da aplicação, gerenciando autenticação segura, persistência de dados de geolocalização em tempo real e regras de negócio do marketplace.

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)

## 📋 Funcionalidades Principais

- **Autenticação JWT:** Sistema seguro de Login e Registro com criptografia de senha (Bcrypt).
- **Gestão de Pets:** CRUD completo para animais, incluindo armazenamento de raça, peso e fotos.
- **Rastreamento IoT:** Endpoints dedicados para receber coordenadas de latitude/longitude (simulando hardware TK-Star).
- **Segurança:** Proteção de rotas privadas via Middleware e tratamento de CORS.

---

## 🔒 Nota de Segurança (Variáveis de Ambiente)

Seguindo as melhores práticas de **Segurança da Informação** e metodologias **DevSecOps**, arquivos contendo credenciais sensíveis (como `.env`) **não são versionados** em repositórios públicos (GitHub/GitLab). Isso previne vazamento de chaves de API, segredos de criptografia e acesso não autorizado ao banco de dados.

Para executar este projeto, você precisará configurar as variáveis locais conforme instruído abaixo.

---

## 🚀 Como Rodar o Projeto

### 1. Pré-requisitos
Certifique-se de ter instalado:
- [Node.js](https://nodejs.org/) (Versão 16 ou superior)
- [NPM](https://www.npmjs.com/)

### 2. Instalação
Clone o repositório e instale as dependências:

# Entre na pasta
cd patrulha-animal-backend

# Instale os pacotes
npm install

# Configuração do Ambiente (.env)
Crie um arquivo chamado .env na raiz do projeto. Copie e cole o modelo abaixo. 

.env enviado nos comentários da entrega!!

# Execução
Inicie o servidor em modo de desenvolvimento:

npm run dev

# O terminal deverá exibir:

Servidor rodando na porta 3000 🟢 MongoDB Conectado com Sucesso!

# APÓS ISSO, IR PARA A PASTA FRONTEND...
