# Descrição Geral

Este código realiza a integração com a API da Marvel para obter dados sobre personagens, quadrinhos e eventos, e os armazena em um banco de dados SQLite. Além disso, ele exibe os dados extraídos em formato de tabelas utilizando a biblioteca pandas.

## Funções

### 1. `get_api_keys()`
- **Descrição**: Obtém as chaves de API públicas e privadas do usuário a partir do `userdata` (utilizado no Google Colab).
- **Retorno**: Retorna uma tupla contendo a chave pública e a chave privada.

![SecretKeys](https://github.com/user-attachments/assets/f9bb5e2d-511f-4b0c-b08f-ed19af71a9bd)

### 2. `generate_md5_hash(public_key, private_key)`
- **Descrição**: Gera um hash MD5 necessário para autenticação na API da Marvel.
- **Parâmetros**:
  - `public_key` (str): A chave pública da API.
  - `private_key` (str): A chave privada da API.
- **Retorno**: Retorna o hash MD5 gerado como uma string.

### 3. `fetch_data_from_api(endpoint, public_key, hash_md5)`
- **Descrição**: Realiza uma requisição GET para a API da Marvel com os parâmetros fornecidos.
- **Parâmetros**:
  - `endpoint` (str): O endpoint da API a ser acessado (ex: "v1/public/characters").
  - `public_key` (str): A chave pública da API.
  - `hash_md5` (str): O hash MD5 gerado para autenticação.
- **Retorno**: Retorna os dados da API no formato JSON.
- **Exceções**: Levanta uma exceção `requests.exceptions.RequestException` em caso de erro na requisição.

### 4. `create_tables(cursor)`
- **Descrição**: Cria as tabelas no banco de dados SQLite, caso não existam.
- **Parâmetros**:
  - `cursor` (sqlite3.Cursor): O cursor da conexão com o banco de dados.
- **Tabelas Criadas**:
  - `characters`: Armazena dados de personagens, com os campos `id`, `name` e `description`.
  - `comics`: Armazena dados de quadrinhos, com o campo `comic_title`.
  - `events`: Armazena dados de eventos, com os campos `title`, `description`, `start` e `end`.

### 5. `insert_data_into_db(cursor, data, table_name)`
- **Descrição**: Insere dados extraídos da API na tabela especificada do banco de dados.
- **Parâmetros**:
  - `cursor` (sqlite3.Cursor): O cursor da conexão com o banco de dados.
  - `data` (list): A lista de dados a ser inserida na tabela.
  - `table_name` (str): O nome da tabela onde os dados serão inseridos (pode ser "characters", "comics" ou "events").
- **Exceções**: Nenhuma exceção é explicitamente levantada, mas erros podem ocorrer durante a inserção de dados no banco de dados.

### 6. `main()`
- **Descrição**: Função principal que executa o processo completo de:
  1. Obtenção das chaves de API.
  2. Geração do hash MD5.
  3. Extração dos dados de personagens, quadrinhos e eventos da API da Marvel.
  4. Conexão ao banco de dados SQLite.
  5. Criação das tabelas no banco de dados.
  6. Inserção dos dados nas tabelas.
  7. Leitura dos dados das tabelas usando pandas.
  8. Exibição dos dados das tabelas.
- **Exceções**:
  - Captura de exceções de requisição à API (`requests.exceptions.RequestException`).
  - Captura de exceções de banco de dados (`sqlite3.DatabaseError`).
  - Captura de exceções gerais (`Exception`).

## Fluxo do Código

1. **Obtendo as Chaves de API**: As chaves públicas e privadas são obtidas da configuração do Google Colab.
2. **Gerando o Hash MD5**: O código gera o hash MD5 necessário para autenticação na API da Marvel.
3. **Requisição à API**: São realizadas requisições GET para os endpoints de personagens, quadrinhos e eventos, usando as chaves e o hash gerado.
4. **Conexão com o Banco de Dados**: Conecta-se ao banco de dados SQLite e cria as tabelas necessárias, caso ainda não existam.
5. **Inserção de Dados**: Insere os dados obtidos da API nas tabelas correspondentes no banco de dados.
6. **Exibição dos Dados**: Lê os dados do banco de dados usando pandas e exibe os resultados em formato de tabela.

## Exemplo de Saída

Após a execução do código, as tabelas com os dados extraídos da API da Marvel serão exibidas, como mostrado abaixo:

### Tabela de Personagens:

| id  | name         | description      |
| --- | ------------ | ---------------- |
| 1   | Spider-Man   | A hero           |
| 2   | Iron Man     | A billionaire    |
| ... | ...          | ...              |

### Tabela de Quadrinhos:

| id  | comic_title              |
| --- | ------------------------ |
| 1   | Amazing Spider-Man       |
| 2   | Iron Man #1              |
| ... | ...                      |

### Tabela de Eventos:

| id  | title        | description | start       | end         |
| --- | ------------ | ----------- | ----------- | ----------- |
| 1   | Secret Wars | Big battle  | 2015-05-01  | 2015-10-01  |
| ... | ...          | ...         | ...         | ...         |

## Dependências

### Bibliotecas:
- `hashlib`: Para gerar o hash MD5.
- `requests`: Para realizar as requisições HTTP.
- `pandas`: Para trabalhar com tabelas e exibir os dados.
- `sqlite3`: Para interagir com o banco de dados SQLite.
- `google.colab.userdata`: Para obter as chaves de API no ambiente do Google Colab.
