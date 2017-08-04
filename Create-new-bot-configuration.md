- Inicialmente você precisa ter um aplicativo de Facebook criado. Se você ainda não tem um aplicativo, crie através do [dashboard do Facebook Developers](https://developers.facebook.com/apps/).
- Você precisará das seguintes informações para configurar o bot da sua página:
  - `community_id`: Número de identificação da sua comunidade no BONDE
  - `messenger_app_secret`: Chave secreta do seu aplicativo de Facebook
  - `messenger_validation_token`: Token de acesso para acessar o servidor do bot
  - `messenger_page_access_token`: Token de acesso à página do Facebook
- Não sabe onde conseguir essas informações? Abaixo segue explicação detalhada de como pegar cada uma das informações que você precisa pra configurar seu bot.

## Achando o valor de `community_id`

- Primeiro você precisa criar uma comunidade no [BONDE](https://app.bonde.org)
- Faça login usando suas credenciais do BONDE:
<img width="507" alt="screen shot 2017-07-14 at 11 22 13" src="https://user-images.githubusercontent.com/5435389/28216100-b8698ac6-6886-11e7-91ea-f2618a3f1e4f.png">

- No final da página de listagem de comunidade, clique em **Crie uma nova comunidade**:
<img width="506" alt="screen shot 2017-07-14 at 11 22 59" src="https://user-images.githubusercontent.com/5435389/28216127-dfa34ce4-6886-11e7-8d3f-fbbbe220842e.png">


- Preencha o formulário com os dados da sua comunidade:
<img width="449" alt="screen shot 2017-07-14 at 11 23 56" src="https://user-images.githubusercontent.com/5435389/28216156-fdab600a-6886-11e7-87e5-9754914dd13f.png">


- No banco de dados, rode a seguinte query, substituindo `beta` pelo nome da sua comunidade ou parte do nome:
```sql
select * from communities where name ~*'beta';
```
<img width="662" alt="screen shot 2017-07-14 at 11 32 02" src="https://user-images.githubusercontent.com/5435389/28216429-18166a1a-6888-11e7-97bd-c7445750bffd.png">

- Copie campo **id** e guarde em algum lugar pois usaremos posteriormente.

## Achando o valor de `messenger_app_secret`

- Acesse o painel do seu aplicativo do Facebook e clique em **mostrar**. Insira sua senha do Facebook para poder visualizar essa informação:
<img width="1199" alt="screen shot 2017-07-14 at 11 34 54" src="https://user-images.githubusercontent.com/5435389/28216573-8de356d6-6888-11e7-8b45-4d318d8e7107.png">

- Copie o valor exibido e guarde em algum lugar pois usaremos posteriormente.


## Achando o valor de `messenger_validation_token`

- Essa informação está no servidor que o bot está hospedado, configurada na variável de ambiente `MESSENGER_VALIDATION_TOKEN`
- Peça para que o administrador do servidor te dê permissão de acesso via ssh e execute o seguinte comando:
```bash
ssh ubuntu@staging.bonde.org dokku config bot
```
- Copie o valor de `MESSENGER_VALIDATION_TOKEN` e guarde em algum lugar pois usaremos posteriormente.


## Achando o valor de `messenger_page_access_token`

- Acess o painel do seu aplicativo do Facebook
- Clique em **Messenger** no menu lateral:
<img width="310" alt="screen shot 2017-07-14 at 12 58 11" src="https://user-images.githubusercontent.com/5435389/28220056-798226ca-6894-11e7-8075-68d04c77aae7.png">

- Na seção **Geração de token** selecione sua página:
<img width="959" alt="screen shot 2017-07-14 at 13 01 18" src="https://user-images.githubusercontent.com/5435389/28220091-96428872-6894-11e7-8f4d-bcd020b1359e.png">

- Clique sobre o token gerado para copiar e, guarde em algum lugar pois usaremos posteriormente.


# Cadastrando um novo bot

- Antes de configurar um novo bot, é necessário que você gere um JWT token para que você faça requisições autenticadas para a API do GraphQL.
- Para isso, use a query de GraphQL abaixo para gerar o JWT token, substituindo os valores de `email` e `password` para as suas credenciais do BONDE:
```graphql
mutation {
  authenticate(input: { email: "email", password: "password" }) {
    jwtToken
  }
}
```

- Eu sugiro que use o [app graphiql feito em electron](https://github.com/skevy/graphiql-app) para customizar os headers da requisição. (É necessário alterar os headers para autenticarmos as requisições GraphQL)
- Copie o valor de jwtToken da última query que rodamos:
<img width="1002" alt="screen shot 2017-07-14 at 13 13 13" src="https://user-images.githubusercontent.com/5435389/28220529-3ae128ec-6896-11e7-88e6-9a4bac230fb6.png">

- Clique em **Edit HTTP Headers**:
<img width="1002" alt="screen shot 2017-07-14 at 13 13 13" src="https://user-images.githubusercontent.com/5435389/28220569-60bed01e-6896-11e7-942b-19592ceb4fdf.png">

- Clique em **Add Header**
<img width="1000" alt="screen shot 2017-07-14 at 13 14 45" src="https://user-images.githubusercontent.com/5435389/28220603-7f4c5bd2-6896-11e7-8274-8e3402811264.png">

- Configure a chave e o valor do header da seguinte maneira:
<img width="897" alt="screen shot 2017-07-14 at 13 16 27" src="https://user-images.githubusercontent.com/5435389/28220667-bb515fc4-6896-11e7-8bf7-5262d0ddac1f.png">

- Clique em **Save** e depois fora do modal de configuração dos headers

- Agora chegou a hora de usar as informações que a gente guardou anteriormente. Substitua os valores de `community_id`, `messenger_app_secret`, `messenger_validation_token` e `messenger_page_access_token`. E também substitua o valor `Nossa Resistência` pelo nome da sua página

```graphql
# 
# Create a Bot
# - Required to use the `authorization` header with JWT token
# 
mutation {
  createBot(input: {
    botData: "{\"community_id\": 63, \"messenger_app_secret\": \"3ac9e851b54a8c4ee222ad936a5e5999\", \"messenger_validation_token\": \"resistenciadosprogramadoresindependentes\", \"messenger_page_access_token\": \"EAAHKNjVq2nkBADMI0NCvUlA465lAc6PLqyEFwJc0Nb7Ncz6gTkSy23Joy9RN8KTn4VHLAXi4qE2ESrE7V9ippiEW2VenZCqNYYsnWFNXwoPERN7cYfAsf8ghfu7mqpVIzcdX6GJ5FVZBoP6B2UJvhBUZAZCgfJEsO8wGTnPUxBiOZCZCFOCCca\", \"data\": { \"name\": \"Nossa Resistência\", \"m_me\": \"https://m.me/nossaresistencia\", \"image_url\": \"http://bit.ly/2vp1MCr\" }}"
  }) {
    json
  }
}
```

- Rode a mutation acima e reinicie o servidor do bot:
```bash
ssh ubuntu@staging.bonde.org dokku ps:restart bot
```

- Acesse o painel do seu aplicativo do Facebook e clique em **Messenger** no menu lateral:
<img width="259" alt="screen shot 2017-07-14 at 13 30 04" src="https://user-images.githubusercontent.com/5435389/28221163-9f798e28-6898-11e7-833b-ec54b2d23d4c.png">

- Na seção **Webhook**, clique em **Configurar webhook**:
<img width="964" alt="screen shot 2017-07-14 at 13 30 50" src="https://user-images.githubusercontent.com/5435389/28221193-bb466cde-6898-11e7-8cbb-e925947c6a78.png">

- Preencha o campo **URL de retorno de chamada** com a URL do servidor do bot, apontando pro endpoint do seu bot configurado (e.g. `/1` aparece no log depois de reiniciar o servidor), preencha o campo **Verificar token** com o valor da variável de ambiente `MESSENGER_VALIDATION_TOKEN`, selecione todos os checkboxes fornecidos e clique em **Verificar e salvar**:
<img width="824" alt="screen shot 2017-07-14 at 13 32 18" src="https://user-images.githubusercontent.com/5435389/28221376-735a4f70-6899-11e7-8c61-57a4672ec795.png">

- Após a salvar, ainda na seção **Webhook**, selecione sua página:
<img width="932" alt="screen shot 2017-07-14 at 13 36 15" src="https://user-images.githubusercontent.com/5435389/28221411-8cda4838-6899-11e7-8958-eb40b36b5b2d.png">

- Clique em **inscrever-se**:
<img width="935" alt="screen shot 2017-07-14 at 13 37 20" src="https://user-images.githubusercontent.com/5435389/28221431-9c5c3d48-6899-11e7-9c61-19931d67d59e.png">

- Pronto! Agora seu bot está conectado e responderá às interações dos usuários:
<img width="261" alt="screen shot 2017-07-14 at 13 44 01" src="https://user-images.githubusercontent.com/5435389/28221663-8c5bf766-689a-11e7-9af8-a1193e361456.png">
