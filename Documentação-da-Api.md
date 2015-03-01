# _LayerAPI_
O Layer api permite efetuar diversas operações com base em layers, como salvar, listar e selecionar determinado conjunto com algumas opções.


| identificador | método | url | parâmetros |
| ----------------- | ----------------- | ----------------- | ----------------- |
| 1. Get | get | http://magicsurfacebr.appspot.com/layer/get | id, [ options ] |
| 2. List | get | http://magicsurfacebr.appspot.com/layer/list | options |
| 3. Save | post | http://magicsurfacebr.appspot.com/layer/save | form |

1. **Get**:
    1. id:
        * O id do layer que deseja pegar informações.
    1. options:
        * **include_images**: [ALL] --> lista as imagens relacionadas com o layer

2. **List**:
    2. options:
         * **include_layers**: [ALL --> lista todos os layers que existem no banco.

3. **Save**:
    3.  form:
        * name, latitude, longitude[, radius]

# _ImageLayerAPI_
Parte da API responsável pelo tratamento e manipulação de imagens.


| identificador | método | url | parâmetros |
| ----------------- | ----------------- | ----------------- | ----------------- |
| 1. Get | get | http://magicsurfacebr.appspot.com/image_layer/get |  |
| 2. Save | post | http://magicsurfacebr.appspot.com/image_layer/save | form |

1. **Get**:
    * retorna uma url para se efetuar o upload das imagens, sem essa url nada irá ser salva no banco.

2. **Save**:
    2. form
        * layer_id, file --> retorna uma nova url para upload.