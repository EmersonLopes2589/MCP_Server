# MCP Server

Servidor MCP (Model Context Protocol) com integração de banco de dados SQLite.

## Descrição

Este é um servidor MCP que fornece uma interface para acesso e manipulação de dados em banco de dados SQLite.

## Arquivos Principais

- `main.py` - Servidor principal
- `Banco.py` - Módulo de gerenciamento de banco de dados
- `db.sqlite` - Banco de dados SQLite
- `rodar.bat` - Script de inicialização

## Requisitos

- Python 3.x
- SQLite3
- Bibliotecas MCP necessárias

## Uso

Para iniciar o servidor:
```bash
python main.py
```

Ou no Windows:
```bash
rodar.bat
```

## Configuração

O servidor se conecta a um banco de dados SQLite local definido em `Banco.py`.
