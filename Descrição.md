# **Projeto Article+**
## Descrição Geral
O Projeto Article+ é uma aplicação web que visa armazenar artigos e textos de usuários, criando um repositório centralizado.

## Funcionamento
* O sistema exibirá artigos e textos escritos pelos usuários.
* Os usuários poderão realizar pesquisas por título, autor e assuntos.
* Os autores terão a capacidade de alterar o nome, conteúdo e assuntos dos artigos que escreveram.
* Cada artigo será composto por:
  * Nome (obrigatório)
  * Texto (obrigatório)
  * Autor (obrigatório)
  * Thumbnail (imagem representativa, se disponível)
  * Vários assuntos relacionados
* Cada usuário será composto por:
  * Nome (obrigatório)
  * E-mail (obrigatório)
  * Tipo (obrigatório)
  * Foto
* As relações entre entidades serão:
  * Relação 1:N: Um autor pode possuir vários artigos, mas cada artigo terá apenas um autor.
  * Relação N:N: Um assunto pode ser associado a vários artigos, e um artigo pode abordar vários assuntos.
* A requisição Ajax será utilizada para notificar quando novos artigos forem postados.
## Usuários
Existirão dois tipos de usuários:

* Admin:
  * Poderá excluir qualquer artigo.
  * Terá acesso a um painel de administração.
* Editores:
  * Podem editar apenas seus próprios artigos.
  * O cadastro de usuários será realizado pelo admin, que criará a conta e a enviará para o usuário.
  * Editores logados poderão publicar, editar ou excluir seus próprios artigos.
## Detalhes do Projeto
O projeto incluirá campos para criação de usuário:

* Nome do usuário
* E-mail do usuário
* Senha do usuário
* Data do post
* Thumbnail do post
* Seleção do autor para pesquisa
* Seleção de post público ou privado
* Seleção de assuntos para pesquisa