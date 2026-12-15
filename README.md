# Cadastro de Pacientes com TDD

Sistema de cadastro de pacientes em Python, desenvolvido com **Test-Driven Development (TDD)**: os testes foram escritos antes da implementação, seguindo o ciclo *red → green → refactor*.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![unittest](https://img.shields.io/badge/unittest-testes-2E7D32?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

## Funcionalidades

- Cadastro de paciente com nome completo, data de nascimento, CPF, telefone, gênero e e-mail
- Validação de cada campo (CPF com 11 dígitos, formato de e-mail, data, etc.)
- Menu interativo no terminal para cadastrar e listar pacientes

## Estrutura

```
cadastro-paciente-tdd/
├── src/
│   ├── paciente.py      # Classe Paciente e validações
│   └── validadores.py   # Funções de validação reutilizáveis
├── tests/
│   └── test_paciente.py # Testes unitários
├── main.py              # Menu interativo
└── requirements.txt
```

## Como executar

```bash
python -m venv venv
source venv/bin/activate   # No Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Rodar os testes:

```bash
python -m unittest discover -s tests
```

Rodar o sistema:

```bash
python main.py
```

## Autor

Guilherme Cristian · [LinkedIn](https://www.linkedin.com/in/guilherme-cristian01/) · [GitHub](https://github.com/GuilhermeCristia)
