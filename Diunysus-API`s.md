API que busca todas as dívidas de um CPF:

```
URI:/dionysus/getDebts/{cpf}/{pagina}/{tamanho da pagina}
OUTPUT (quando não encontra o dado):

{
    "data": {
        "debts": [],
        "registerFound": 0
    },
    "errors": []
}

OUTPUT (quando o dado é encontrado):
{
    "data": {
        "debts": [
            {
                "originDate": "2017-04-29",
                "lastUpdate": "2018-06-29",
                "description": "Pink dye hair",
                "status": "OPPEN",
                "value": 12552.22,
                "locale": "en_US"
            }
        ],
        "registerFound": 25
    },
    "errors": []
}
```

API que traz as informações da última busca por um CPF:

```
URI:/dionysus/getLastSearch/{cpf}
OUTPUT:
{
    "data": {
        "date": "2003-10-13",
        "establishment": {
            "city": "São Paulo",
            "name": "Loja das purpurinas"
        }
    },
    "errors": []
}
```