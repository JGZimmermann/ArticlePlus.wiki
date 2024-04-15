# **Projeto Article+**
## Descrição Geral
O Projeto Article+ é uma aplicação web que visa armazenar artigos e textos de usuários, criando um repositório centralizado.

## Funcionamento
* O sistema exibirá artigos e textos escritos pelos usuários.
* Os usuários poderão realizar pesquisas por título, autor e assuntos.
* Os autores terão a capacidade de publicar varios artigos e alterar os artigos que escreveram.
* Os administradores poderão criar novos usuários e editar as informaçõesm dos usuários já existentes.
* Cada artigo será composto por:
  * Titulo (obrigatório)
  * Texto (obrigatório)
  * Autor (obrigatório)
  * Data da postagem (obrigatório)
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
O projeto incluirá seguintes campos:

Campos para usuário
* Nome (obrigatório)
* E-mail (obrigatório)
* Senha (obrigatório)
* Foto

Campos para o post
* Titulo (obrigatório)
* Descrição (obrigatório)
* Autor (obrigatório)
* Data (obrigatório)
* Thumbnail
* Seleção de post público ou privado
* Seleção de assuntos para pesquisa