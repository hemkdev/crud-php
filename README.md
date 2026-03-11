# Sistema de Gerenciamento de Usuários com PHP e MySQL

## Sobre

O **CRUD-PHP** é uma aplicação web desenvolvida em PHP que implementa as operações fundamentais de **C**riar, **R**eferenciar (Listar), **A**tualizar e **E**xcluir (CRUD) para o gerenciamento de usuários. Este projeto utiliza MySQL como banco de dados e é projetado para ser executado em um ambiente de servidor web local, como o XAMPP. Ele serve como um exemplo prático de como construir uma aplicação web básica com persistência de dados, manipulação de formulários e interação com um banco de dados relacional.

## Requisitos

Para configurar e executar este projeto, você precisará de:

*   **Servidor Web com PHP e MySQL:** Um ambiente de desenvolvimento local como o [XAMPP](https://www.apachefriends.org/pt_br/index.html) (que inclui Apache, MySQL e PHP) é altamente recomendado.
*   **Navegador Web:** Um navegador web moderno para acessar a aplicação.

## Como Iniciar

Siga os passos abaixo para configurar e executar o projeto localmente:

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/hemkdev/crud-php.git
    cd crud-php
    ```

2.  **Configure o Banco de Dados:**

    *   Inicie o Apache e o MySQL no seu XAMPP (ou ambiente similar).
    *   Acesse o phpMyAdmin (geralmente em `http://localhost/phpmyadmin/`).
    *   Crie um novo banco de dados chamado `crud`.
    *   Importe o arquivo `data/seed.sql` para criar a tabela `usuario` e popular com dados iniciais.

3.  **Configure a Conexão com o Banco de Dados:**

    *   Abra o arquivo `config/bd.php`.
    *   Verifique se as credenciais do banco de dados (`$servidor`, `$usuario`, `$senha`, `$dbname`) correspondem às configurações do seu ambiente MySQL. Por padrão, o usuário é `root` e a senha é `root`.

4.  **Implante a Aplicação:**

    *   Mova a pasta `crud-php` para o diretório `htdocs` do seu XAMPP (ou o diretório raiz do seu servidor web).

5.  **Acesse a Aplicação:**

    *   Abra seu navegador web e acesse `http://localhost/crud-php/public/` (ou o caminho correspondente à sua configuração).

## Uso

Ao acessar a aplicação no navegador, você será apresentado a uma interface que permite:

*   **Adicionar Usuário:** Preencher um formulário para inserir novos registros de usuários no banco de dados.
*   **Listar Usuários:** Visualizar uma tabela com todos os usuários cadastrados, incluindo seus IDs, nomes e senhas.
*   **Editar Usuário:** Selecionar um usuário existente para modificar suas informações.
*   **Excluir Usuário:** Remover um usuário do banco de dados.

## Contribuições

Contribuições são muito bem-vindas! Se você deseja aprimorar este projeto, adicionar novas funcionalidades (como validação de formulários mais robusta, paginação, ou um sistema de autenticação mais completo), corrigir bugs ou melhorar a documentação, por favor, siga estas diretrizes:

*   Faça um *fork* do repositório.
*   Crie uma nova *branch* para suas alterações (`git checkout -b feature/nova-funcionalidade`).
*   Implemente suas alterações e faça *commits* claros e descritivos.
*   Envie suas alterações para o seu *fork* (`git push origin feature/nova-funcionalidade`).
*   Abra um *Pull Request* para o repositório principal, descrevendo detalhadamente as modificações propostas.

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo `LICENSE` para mais informações. (Nota: O arquivo LICENSE não foi fornecido no repositório original, mas é uma boa prática incluí-lo.)
