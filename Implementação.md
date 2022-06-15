# Front-end

[Repositório do fork do front-end (Clonar da branch develop)](https://github.com/Hwooh/restaurante-escola-front/tree/develop   )
  
# Back-end

[Repositório do fork da API (Clonar da Main):](https://github.com/Hwooh/restaurante-escola-api/tree/main   )

* 1-) Abrir a API 
* 2-) Mudar o application.properties para usar a porta desejada, no caso a minha é 3306
![image](https://user-images.githubusercontent.com/62123170/173908523-6cc49570-7dcd-41ef-8b8c-de7a1593ca0c.png)
* 3-) Navegar até a pasta "security" e executar o SecurityConfigurations.Java
* 4-) Pegar a senha Criptografada gerada
* 5-) Fazer insert na tabela “usuário” de um email e na senha colocar a senha criptografada gerada anteriormente
* 6-) Com isso em mãos, fazer um post na rota /auth com os parametros email e senha, com os valores inseridos no banco para gerar o token (imagem de exemplo)
