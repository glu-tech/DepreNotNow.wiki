# Passos para executar o backend da aplicação

***

## Pré-requisitos
Além dos requisitos que se encontra [nessa documentação](https://github.com/glu-tech/DepreNotNow/wiki/Prerequisites), necessário instalar o conteúdo no arquivo: [requirements.txt](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/requirements.txt).

## Obtendo as fontes
Primeiro, faça um fork do repositório do DepreNotNow para que você possa fazer uma pull request. Em seguida, clone seu fork localmente:

`git clone https://github.com/<<<your-github-account>>>/DepreNotNow.git`

Ocasionalmente, você desejará mesclar alterações no repositório upstream (o repositório de código oficial) com seu fork.

```
cd DepreNotNow
git checkout main
git pull https://github.com/glu-tech/DepreNotNow.git main
```

Gerencie quaisquer conflitos de mesclagem, confirme-os e, em seguida, envie-os para sua bifurcação.

## Construir e executar

Levando em consideração que todas as dependências estejam devidamente instaladas de acordo com os pré-requisitos citados nesta documentação.
Para conseguir subir os áudios, é necessário criar um S3 - Bucket na AWS com o nome: _depre-not-now_, e configurar sua chave de acesso dentro do projeto.
Então crie um arquivo na raiz do projeto backend `Backend\Services\Core.API\API\src\`, chamado **.env.json**, onde deve conter o seguinte conteúdo:
```json
{
    "AWSAccessKeyId": "YOUR_ACCESS_KEY_ID_OF_AWS",
    "AWSSecretKey": "YOUR_SECRET_KEY_ID_OF_AWS"
}
```
Execute dentro da pasta do repositório DepreNotNow:

```
cd .\Backend\Services\Core.API\API\src\
python3 -m flask run --host=0.0.0.0
```

> **Observação:** _Se acaso essa for a primeira vez que você estiver executando o backend da aplicação. Irá demorar algum tempo para poder gerar as pastas, baixar as playlists de áudios e criar os binaural beats de base, para não onerar tempo durante os respectivos uso.
Para desabilitar esse **start**, necessário acessar o arquivo [app.py](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/app.py) e comentar a linha `startup.start()` que executa o preprocessamento dos áudios_.

## Swagger

Para acessar o SwaggerUI da aplicação, basta acessar [seu localhost na porta 5000](http://localhost:5000/)

***

Caso queira as requições disponíveis na aplicação em formato JSON, basta acessar o arquivo: [Requests_DepreNotNow.json](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/Requests_DepreNotNow.json)