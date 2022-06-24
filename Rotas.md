## Rotas

_Para acessar todas as rotas, é preciso que a pessoa usuária esteja autenticada e autorizada. Para isso é preciso fazer login na rota de autenticação (auth)._

<details>

<summary id="auth"><strong>:triangular_flag_on_post: Rotas POST | AUTH</strong></summary>
  
  - ####  `http://localhost:3000/auth`
  
    Autentica e autoriza as credenciais da pessoa usuária e possibilita acessar as demais rotas.
 
      <details>
       
       <summary><h5>:green_circle: Retorno de sucesso | Status 200</h5></summary>

       ###### Se o login for feito com sucesso, será gerado um token com expiração em 6h e o resultado retornado deverá ser conforme exibido abaixo

     ```json
       {
           "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXlsb2FkIjp7ImlkIjo1LCJkaXNwbGF5TmFtZSI6InVzdWFyaW8gZGUgdGVzdGUiLCJlbWFpbCI6InRlc3RlQGVtYWlsLmNvbSIsImltYWdlIjoibnVsbCJ9LCJpYXQiOjE2MjAyNDQxODcsImV4cCI6MTYyMDY3NjE4N30.Roc4byj6mYakYqd9LTCozU1hd9k_Vw5IWKGL4hcCVG8"
       }

     ```

       ⚠️ O token anterior é fictício.

      </details>
      <details>
       
       <summary><h5>:red_circle: Retorno de erro | Status 400</h5></summary>

       ###### Se a requisição não tiver todos os campos devidamente preenchidos(não pode haver campos em branco), o resultado retornado deverá ser conforme exibido abaixo

     ```json

       {
           "message": "Alguns campos obrigatórios estão faltando"
       }

     ```
       ###### Se a requisição receber um par de `email` e `password` errados/inexistentes, o resultado retornado deverá ser conforme exibido abaixo

     ```json

       {
           "message": "Campos inválidos"
       }

     ```

      </details>

</details>

<details>

<summary><strong>:triangular_flag_on_post: Rotas GET</strong></summary>
  
  - ####  `http://localhost:3000/users`
  
    Retorna com sucesso todas as pessoas usuárias cadastradas no banco de dados.
 
      <details>
       
       <summary><h5>:green_circle: Retorno de sucesso | Status 200</h5></summary>

     ```json
     [
       {
           "id": 1,
           "displayName": "Lewis Hamilton",
           "email": "lewishamilton@gmail.com",
           "image": "https://upload.wikimedia.org/wikipedia/commons/1/18/Lewis_Hamilton_2016_Malaysia_2.jpg"
       },

       /* ... */
     ]
     ```

      </details>
      <details>
       
       <summary><h5>:red_circle: Retorno de erro | Status 404</h5></summary>

       ###### Se a requisição não trouxer nenhuma pessoa usuária, o resultado retornado deverá ser conforme exibido abaixo

     ```json

       {
           "message": "Pessoas usuárias não encontradas. Por favor, tente novamente."
       }

     ```

      </details>
 
 <hr />

  - #### `http://localhost:3000/users/{id}`
  
    Retorna com sucesso a pessoa usuária cadastrada no banco de dados pelo `id`, com um status http `200`.
 
       <details>
       
       <summary><h5>:green_circle: Retorno esperado</h5></summary>

     ```json
     {
       "id": 1,
       "displayName": "Lewis Hamilton",
       "email": "lewishamilton@gmail.com",
       "image": "https://upload.wikimedia.org/wikipedia/commons/1/18/Lewis_Hamilton_2016_Malaysia_2.jpg"
     }
     ```

      </details>
 
 <hr />
 
   // _Inserir conteúdo_
  
  <details>

  <summary><strong>:triangular_flag_on_post: Rotas PUT</strong></summary>

    // _Inserir conteúdo_

  </details>

</details>

<details>

<summary><strong>:triangular_flag_on_post: Rotas POST</strong></summary>
  
 // _Inserir conteúdo_

</details>

<details>

<summary><strong>:triangular_flag_on_post: Rotas PUT</strong></summary>
  
  // _Inserir conteúdo_

</details>

<details>

<summary><strong>:triangular_flag_on_post: Rotas DELETE</strong></summary>
  
  // _Inserir conteúdo_

</details>
