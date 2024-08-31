# Esta e a Wiki do Projeto Local Help

***

![image](https://github.com/user-attachments/assets/569122fb-0848-4957-b836-7b1722a701ad)

## Equipe

***

Brenda Pereira,
Joao Salles,
Guilherme Barreto,
Leonardo Bertoletti,
Lucas Vieira,
Mauricio Krziminski.

***


### Sobre o projeto

Local Help é uma plataforma que conecta pessoas que desejam oferecer ajuda a abrigos locais com necessidades específicas. A aplicação facilita a identificação e entrega de recursos diretamente onde são mais necessários, promovendo o apoio comunitário.

***

## Tecnologias

# Frontend
No frontend decidimos utilizar Javascript juntamente com framework React.JS.

# Backend
No backend decidimos utlizar Go Language juntamente com framework Gin e SQL Boiler para o ORM.


***

## Como utilizar a aplicacao
1. Clonar o Repositório
Primeiro, clone o repositório do projeto em sua máquina local:

bash
Copy code
git clone https://github.com/seu-usuario/local-help.git
2. Configurar as Variáveis de Ambiente
Certifique-se de configurar as variáveis de ambiente necessárias para o funcionamento da aplicação. Crie um arquivo .env na raiz do projeto e adicione as seguintes variáveis (substitua os valores conforme necessário):

env
Copy code
# Configurações do Banco de Dados
![image](https://github.com/user-attachments/assets/85cddfaa-0e52-4761-b594-c19e880386bc)


DB_HOST=db
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=admin
DB_NAME=localhelp

# Configurações do JWT
JWT_SECRET=my_secret_key

# Porta da API
API_PORT=8080
3. Subir os Containers com Docker
A aplicação utiliza Docker para gerenciar o ambiente de desenvolvimento. Para iniciar os containers, utilize o comando:

bash
Copy code
docker-compose up --build
Este comando irá construir as imagens necessárias e iniciar os containers do banco de dados e da aplicação.

4. Rodar as Migrações do Banco de Dados
Para garantir que o banco de dados esteja atualizado com as tabelas e colunas necessárias, rode as migrações:

bash
Copy code
docker-compose exec app goose -dir ./infrastructure/database/migrations postgres "host=$DB_HOST port=$DB_PORT user=$DB_USER password=$DB_PASSWORD dbname=$DB_NAME sslmode=disable" up
5. Acessar a Aplicação
Após levantar os containers e aplicar as migrações, a aplicação estará disponível para acesso. Você pode acessar o frontend no endereço:

bash
Copy code
http://localhost:3000
E o backend estará rodando na porta especificada no .env, normalmente:

bash
Copy code
http://localhost:8080
6. Testar Endpoints da API
Você pode testar os endpoints da API utilizando ferramentas como Postman ou cURL. Por exemplo, para testar o endpoint de login, você pode fazer uma requisição POST para:

bash
Copy code
POST http://localhost:8080/api/v1/login
Com um corpo de requisição JSON contendo as credenciais do usuário.

7. Desenvolvimento e Deploy
Durante o desenvolvimento, você pode monitorar logs e reiniciar serviços utilizando os comandos padrão do Docker. Para deploy em produção, recomendamos configurar um ambiente adequado com SSL, balanceamento de carga, e outras práticas de segurança e escalabilidade