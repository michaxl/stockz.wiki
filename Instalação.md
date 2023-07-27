Documentação detalhada sobre a instalação do ambiente de desenvolvimento e suas especificidades.

# Back-End
* Tenha o python instalado em sua maquina<br />
  baixe ou clone (`git clone [url-do-projeto]`) o projeto<br />
  * Dentro da pasta do projeto (backend):<br />
    &emsp; execute o comando `py -m venv env`<br />
    &emsp; execute o comando `env\Scripts\activate`<br />
    &emsp; execute o comando `pip install -r requirements.txt`<br />
    &emsp; execute o comando `py manage.py migrate`<br />
    &emsp; execute o comando `py manage.py runserver`<br />

pronto, o back esta pronto para ser consumido pelo front end.<br /> 
caso tenha alguma duvida acesse o nosso [guia de endpoints](-) para verificar os endpoints que são disponibilizados pelo back.

# Front-End
* Tenha o Node.js instalado em sua maquina<br />
baixe ou clone (`git clone [url-do-projeto]`) o projeto<br />
    * Dentro da pasta do projeto (frontend):<br />
    &emsp; execute o comando `npm install`<br />
    &emsp; execute o comando `npm run dev`<br />

pronto, o front esta pronto para consumir o backend.