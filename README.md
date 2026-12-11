<p align="center">
  <img src="assets/header.png" alt="RuneScape Herblore ETL" width="100%">
</p>

<h1 align="center">RuneScape Herblore ETL</h1>

<p align="center">
  Projeto de integração, extração e tratamento de dados da habilidade Herblore do RuneScape 3,
  desenvolvido integralmente em Oracle PL/SQL.
</p>

---

## Sobre o projeto

O **RuneScape Herblore ETL** tem como objetivo automatizar a coleta, o processamento e o armazenamento de informações relacionadas à habilidade Herblore do RuneScape 3.

Desenvolvido com **Oracle Database 21c XE** e **PL/SQL**, o projeto integra diferentes fontes externas, interpreta os dados recebidos e os organiza em uma estrutura relacional.

Entre as informações trabalhadas estão poções, receitas, ingredientes, níveis necessários, experiência obtida, doses, identificadores dos itens, descrições (*examine*) e preços de mercado.

## Funcionalidades

- **Extração de poções:** coleta dados como nível necessário de Herblore, experiência, doses e ingredientes.
- **Gerenciamento de receitas:** organiza as receitas e seus materiais em estruturas relacionais.
- **Identificação de itens:** consulta fontes externas para obter identificadores dos itens na RuneScape Wiki.
- **Extração de descrições:** recupera as descrições (*examine*) dos itens.
- **Consulta de preços:** obtém informações de mercado da Weird Gloop e da API do Grand Exchange.
- **Acompanhamento de preços:** armazena valores atuais e anteriores, datas de atualização e calcula variações absolutas e percentuais.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Oracle Database 21c XE | Gerenciamento e armazenamento dos dados |
| PL/SQL | Desenvolvimento da lógica de processamento |
| `UTL_HTTP` | Consumo de APIs externas |
| Oracle Wallet | Configuração das conexões HTTPS |
| `DBMS_LOB` | Manipulação de grandes volumes de texto (CLOB) |
| `JSON_VALUE` / `JSON_OBJECT_T` | Extração e interpretação de dados JSON |
| `DBMS_SCHEDULER` | Agendamento de execuções periódicas |

### Conceitos aplicados

- Procedures e modularização de código.
- Cursores e estruturas condicionais.
- Operações `INSERT` e `UPDATE`.
- Tratamento de exceções.
- Validação de registros e prevenção de duplicidades.
- Manipulação de CLOB e interpretação de conteúdo textual.
- Conversões numéricas e cálculos de variação de preços.
- Integração com serviços externos por requisições HTTP/HTTPS.

## Fontes de dados

- [RuneScape Wiki](https://runescape.wiki/)
- [Weird Gloop API](https://api.weirdgloop.org/)
- [RuneScape Grand Exchange API](https://prices.runescape.wiki/)

## Fluxo ETL

1. **Extract (Extração):** consumo de APIs externas para obter informações sobre poções, receitas, itens e preços.
2. **Transform (Transformação):** interpretação das respostas, extração dos atributos relevantes e adequação dos dados ao modelo relacional.
3. **Load (Carga):** inserção e atualização dos registros no Oracle Database.

## Objetivos

O projeto busca aprofundar conhecimentos em Oracle PL/SQL por meio de uma aplicação prática de integração e processamento de dados. Também permite explorar consumo de APIs, manipulação de dados estruturados e semiestruturados, modelagem relacional, automação e persistência de informações.

---

## Observação

Este projeto é independente e não possui vínculo oficial com a Jagex ou com RuneScape.
