# Django — projeto de estudo

Projeto introdutório em Django 4.2, com configuração do projeto, uma aplicação simples e rotas de exemplo para respostas HTTP.

## Executar localmente

1. Crie e ative um ambiente virtual Python.
2. Instale Django 4.2: `pip install 'Django==4.2.*'`.
3. Defina `DJANGO_SECRET_KEY` no ambiente para qualquer uso além de desenvolvimento local.
4. Execute `python manage.py migrate` e `python manage.py runserver`.

A chave de desenvolvimento no arquivo de configurações é apenas um fallback local e não deve ser usada em produção. Este projeto é um exercício, não uma aplicação pronta para produção.
