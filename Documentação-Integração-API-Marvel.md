<html>
  <body>
    <!--StartFragment-->
    <html>
      <head></head>
      <body>
        <h1>Documentação Completa do Código</h1>
        <p>Este código realiza uma integração com a API pública da Marvel, obtendo dados sobre personagens, quadrinhos e eventos. Os dados são armazenados em um banco de dados SQLite e são manipulados e exibidos em DataFrames utilizando a biblioteca Pandas.</p>
        <h2>Dependências</h2>
        <p>O código depende das seguintes bibliotecas:</p>
        <ul>
          <li><code inline="">hashlib</code>: Para gerar o hash MD5 necessário para autenticação na API.</li>
          <li><code inline="">requests</code>: Para realizar requisições HTTP à API da Marvel.</li>
          <li><code inline="">pandas</code>: Para manipulação dos dados retornados e exibição em DataFrames.</li>
          <li><code inline="">sqlite3</code>: Para interação com o banco de dados SQLite.</li>
          <li><code inline="">google.colab</code>: Para obter as chaves de API do ambiente do Google Colab.</li>
        </ul>
        <h2>Importação de Bibliotecas</h2>
        <pre><code>
import hashlib
import requests
import pandas as pd
import sqlite3
from google.colab import userdata
        </code></pre>
        <h2>Funções</h2>
        <h3><code inline="">get_api_keys()</code></h3>
        <h4>Descrição</h4>
        <p>Esta função obtém as chaves de API do usuário a partir do ambiente do Google Colab.</p>
        <h4>Retorno</h4>
        <ul>
          <li><strong>Tipo</strong>: <code inline="">tuple</code></li>
          <li><strong>Valor</strong>: Uma tupla contendo a chave pública (<code inline="">PUBLIC_KEY</code>) e a chave privada (<code inline="">PRIVATE_KEY</code>).</li>
        </ul>
        <hr>
        <h3><code inline="">generate_md5_hash(public_key, private_key)</code></h3>
        <h4>Descrição</h4>
        <p>Esta função gera um hash MD5 utilizando o timestamp fixo "1", a chave pública e a chave privada fornecidas. Esse hash é utilizado para autenticação na API da Marvel.</p>
        <h4>Parâmetros</h4>
        <ul>
          <li><code inline="">public_key</code> (str): Chave pública da API.</li>
          <li><code inline="">private_key</code> (str): Chave privada da API.</li>
        </ul>
        <h4>Retorno</h4>
        <ul>
          <li><strong>Tipo</strong>: <code inline="">str</code></li>
          <li><strong>Valor</strong>: O hash MD5 gerado.</li>
        </ul>
        <hr>
        <h3><code inline="">fetch_data_from_api(endpoint, public_key, hash_md5)</code></h3>
        <h4>Descrição</h4>
        <p>Esta função realiza uma requisição HTTP <code inline="">GET</code> para a API da Marvel e retorna os dados de todas as páginas do endpoint solicitado.</p>
        <h4>Parâmetros</h4>
        <ul>
          <li><code inline="">endpoint</code> (str): O endpoint da API que será consultado (ex: "v1/public/characters").</li>
          <li><code inline="">public_key</code> (str): Chave pública da API.</li>
          <li><code inline="">hash_md5</code> (str): Hash MD5 gerado para autenticação.</li>
        </ul>
        <h4>Retorno</h4>
        <ul>
          <li><strong>Tipo</strong>: <code inline="">dict</code></li>
          <li><strong>Valor</strong>: Os dados retornados pela API, no formato JSON.</li>
        </ul>
        <hr>
        <h3><code inline="">create_tables(cursor)</code></h3>
        <h4>Descrição</h4>
        <p>Esta função cria as tabelas necessárias no banco de dados SQLite se elas não existirem.</p>
        <h4>Parâmetros</h4>
        <ul>
          <li><code inline="">cursor</code> (sqlite3.Cursor): Um cursor de banco de dados para executar comandos SQL.</li>
        </ul>
        <h4>Tabelas Criadas</h4>
        <ul>
          <li><strong>characters</strong>: Tabela contendo dados sobre personagens.</li>
          <li><strong>comics</strong>: Tabela contendo dados sobre quadrinhos.</li>
          <li><strong>events</strong>: Tabela contendo dados sobre eventos.</li>
        </ul>
        <hr>
        <h3><code inline="">insert_data_into_db(cursor, data, table_name)</code></h3>
        <h4>Descrição</h4>
        <p>Esta função insere os dados retornados da API nas tabelas correspondentes no banco de dados.</p>
        <h4>Parâmetros</h4>
        <ul>
          <li><code inline="">cursor</code> (sqlite3.Cursor): Um cursor de banco de dados para executar comandos SQL.</li>
          <li><code inline="">data</code> (list): Lista de dados que serão inseridos na tabela.</li>
          <li><code inline="">table_name</code> (str): Nome da tabela onde os dados serão inseridos. Pode ser "characters", "comics" ou "events".</li>
        </ul>
        <h4>Comportamento</h4>
        <ul>
          <li>A função insere os dados na tabela correspondente (<code inline="">characters</code>, <code inline="">comics</code>, ou <code inline="">events</code>) com base no nome da tabela fornecido.</li>
        </ul>
        <hr>
        <h3><code inline="">main()</code></h3>
        <h4>Descrição</h4>
        <p>Esta função é o ponto de entrada do programa. Ela executa todo o processo, desde a obtenção das chaves de API até a inserção dos dados no banco de dados e a exibição dos resultados.</p>
        <h4>Fluxo</h4>
        <ol>
          <li>Obtém as chaves de API utilizando a função <code inline="">get_api_keys()</code>.</li>
          <li>Gera o hash MD5 para autenticação utilizando a função <code inline="">generate_md5_hash()</code>.</li>
          <li>Faz requisições para a API da Marvel utilizando a função <code inline="">fetch_data_from_api()</code> para obter os dados sobre personagens, quadrinhos e eventos.</li>
          <li>Conecta ao banco de dados SQLite e cria as tabelas utilizando a função <code inline="">create_tables()</code>.</li>
          <li>Insere os dados nas tabelas correspondentes utilizando a função <code inline="">insert_data_into_db()</code>.</li>
          <li>Lê os dados das tabelas do banco de dados e os exibe utilizando o Pandas.</li>
        </ol>
        <h4>Exceções Tratadas</h4>
        <ul>
          <li><strong>requests.exceptions.RequestException</strong>: Em caso de erro ao fazer a requisição à API.</li>
          <li><strong>sqlite3.DatabaseError</strong>: Em caso de erro no banco de dados.</li>
          <li><strong>Exception</strong>: Para qualquer erro inesperado que possa ocorrer durante a execução do programa.</li>
        </ul>
        <hr>
        <h2>Exemplo de Execução</h2>
        <ol>
          <li><strong>Obtenção das Chaves de API</strong>: O código começa com a obtenção das chaves públicas e privadas do ambiente do Google Colab.</li>
          <li><strong>Geração do Hash MD5</strong>: Um hash MD5 é gerado utilizando as chaves de API para autenticação.</li>
          <li><strong>Requisição à API da Marvel</strong>: O código realiza requisições à API da Marvel para buscar dados sobre personagens, quadrinhos e eventos.</li>
          <li><strong>Criação de Banco de Dados</strong>: O banco de dados SQLite é criado com tabelas para armazenar os dados.</li>
          <li><strong>Inserção de Dados</strong>: Os dados obtidos da API são inseridos nas respectivas tabelas no banco de dados.</li>
          <li><strong>Exibição dos Dados</strong>: As tabelas de personagens, quadrinhos e eventos são exibidas como DataFrames utilizando o Pandas e gerado arquivos .CSV correspondentes.</li>
        </ol>
        <hr>
        <h2>Exemplo de Saída</h2>
        <p>Após a execução do código, as seguintes tabelas são exibidas:</p>
        <ul>
          <li>
            <p><strong>Tabela de Personagens</strong>:</p>
            <pre>
id | name        | description                   | comics_returned | stories_returned | events_returned
---|-------------|-------------------------------|-----------------|------------------|-----------------
1  | Spider-Man  | A friendly neighborhood hero  | 100             | 50               | 10
            </pre>
            <p><strong>Tabela de Quadrinhos</strong>:</p>
            <pre>
id  | comic_title        | characters_returned | events_returned
----|--------------------|---------------------|-----------------
1   | Amazing Spider-Man | 10                  | 5
            </pre>
            <p><strong>Tabela de Eventos</strong>:</p>
            <pre>
id  | title          | description     | start       | end         | characters_returned | comics_returned
----|----------------|-----------------|-------------|-------------|---------------------|-----------------
1   | Spider-Verse   | Multiverse event| 2023-01-01  | 2023-01-10  | 50                  | 20
            </pre>
          </li>
        </ul>
        <hr>
        <h2>Conclusão</h2>
        <p>Este código integra a API da Marvel, recuperando dados sobre personagens, quadrinhos e eventos e armazenando essas informações em um banco de dados SQLite. Os dados são manipulados e exibidos com o uso de Pandas e gerado arquivos .CSV correspondentes, facilitando a análise e a visualização dos dados.</p>
      </body>
    </html>
    <!--EndFragment-->
  </body>
</html>
