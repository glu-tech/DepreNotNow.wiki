# Passos para executar o backend da aplicação

***

## Pré-requisitos
Além dos requisitos que se encontra [nessa documentação](https://github.com/glu-tech/DepreNotNow/wiki/Prerequisites), necessário instalar o conteúdo no arquivo: [requirements.txt](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/requirements.txt).

**Para instalar as dependências que contém no arquivo: _requirements.txt_ execute: `pip install -r requirements.txt`**
***

### Caso esteja utilizando alguma distribuição Linux, execute os passos abaixo:
1. Execute em um terminal: `sudo apt install -y libswscale-dev ffmpeg libavformat-dev libavcodec-dev libfreetype6-dev libsdl-image1.2-dev libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsdl1.2-dev`
2. Em seguida, caso não esteja, atualize a versão do _pip_ executando: `python -m pip install --upgrade pip`
3. Após a atualização, instale as últimas versões dessas libs, executando: `python3 -m pip install --upgrade pytube ffmpeg setuptools pygame`
4. E por fim, para instalação da lib de tests, execute: `python -m pip install pytest`
***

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
>
> _Para executar a geração de binaural beats é essencial que tenha e esteja habilitado um driver de entrada/saída de áudio._

## Swagger

Para acessar o SwaggerUI da aplicação, basta acessar [seu localhost na porta 5000](http://localhost:5000/)

***

Caso queira as requições disponíveis na aplicação em formato JSON, basta acessar o arquivo: [Requests_DepreNotNow.json](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/Requests_DepreNotNow.json)