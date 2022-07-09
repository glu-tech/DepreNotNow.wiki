# Passos para executar os testes

***

## Pré-requisitos

Além dos requisitos que se encontra [nessa documentação](https://github.com/glu-tech/DepreNotNow/wiki/Prerequisites), necessário instalar o conteúdo no arquivo: [requirements.txt](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/requirements.txt). Após a instalação das bibliotecas contidas no projeto, é necessário instalar a biblioteca de teste: [pytest](https://docs.pytest.org/en/7.1.x/).

## Executando os testes

1. Abra o terminal dentro da pasta: `DepreNotNow\Backend\Services\Core.API\API\src` 
2. Execute o comando: `python3 -m pytest`.
   * Se for a primeira vez, ele irá criar algumas pastas para guardar os áudios.
   * Também vai criar os binaural beats padrões para facilitar os testes e a execução da aplicação. 
   * Além disso, vai baixar as playlists dos estilos musicais, para poder utilizar durante o merge de áudios.
3. Para mudar esses parâmetros ou expandir, basta acessar o arquivo: [startup.py](https://github.com/glu-tech/DepreNotNow/blob/main/Backend/Services/Core.API/API/src/startup.py).