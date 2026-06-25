[README.md](https://github.com/user-attachments/files/29351343/README.md)
# Implantação de Aplicação Web Serverless com AWS Lambda, API Gateway e DynamoDB

## 📋 Descrição do Projeto
Este projeto consiste na criação e implantação de uma aplicação web 100% Serverless (sem servidor) na Amazon Web Services (AWS). A solução utiliza uma arquitetura moderna onde o front-end estático é hospedado de forma segura, comunicando-se com APIs RESTful que gerenciam operações CRUD em um banco NoSQL.

O objetivo principal foi aplicar boas práticas de arquitetura em nuvem, focando em escalabilidade automática, segurança baseada no princípio do menor privilégio e monitoramento contínuo.

---

## 🏗️ Arquitetura da Solução
A arquitetura da aplicação segue o fluxo abaixo:

1. **Front-end:** Hospedado como um site estático no **Amazon S3**.
2. **Roteamento de API:** O front-end faz requisições HTTPS para o **Amazon API Gateway**.
3. **Camada de Computação:** O API Gateway direciona as requisições para funções **AWS Lambda** (Python).
4. **Camada de Dados:** A função Lambda processa as regras de negócio e realiza operações CRUD no **Amazon DynamoDB**.
5. **Segurança:** Todas as permissões de execução são controladas por políticas restritas no **AWS IAM**.
6. **Observabilidade:** Métricas e logs de execução são centralizados no **Amazon CloudWatch**.

---

## 🛠️ Tecnologias e Serviços AWS Utilizados

* **Amazon S3:** Hospedagem do front-end estático (HTML/CSS/JavaScript).
* **Amazon API Gateway:** Criação e gerenciamento de APIs REST.
* **AWS Lambda:** Execução de código orientada a eventos (Python 3.x).
* **Amazon DynamoDB:** Banco de dados NoSQL chave-valor, totalmente gerenciado.
* **AWS IAM:** Criação de Roles e Policies seguindo o princípio de privilégio mínimo.
* **Amazon CloudWatch:** Coleta de logs de erro e monitoramento de performance.

---

## 🚀 Estrutura do Repositório

* `/frontend`: Contém os arquivos de interface do usuário (`index.html`, `script.js`, `style.css`).
* `/backend`: Contém o código da função AWS Lambda (`lambda_function.py`) responsável pela integração com o banco de dados.

---
Desenvolvido por Jussara Araújo -Aluna da AWS Escola da Nuvem 
