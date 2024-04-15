# Descrição geral do projeto
**Projeto Article+**: Uma aplicação web para armazenar artigos e textos de usuários, criando um repositório.

## **Funcionamento:**
* O sistema exibirá artigos e textos dos usuários.
* Os usuários poderão pesquisar por título, autor e assuntos.
* Os autores poderão alterar o nome, conteúdo e assuntos dos artigos que escreveram.
* Cada artigo terá nome, texto e autor, podendo incluir uma thumbnail e vários assuntos.
* Relação 1:N será a relação o autor possuir vários posts e um post ter apenas um autor. 
* Relação N:N será a relação entre um assunto poder ser adicionado a vários posts e um post poder possuir vários assuntos.
* A requisição Ajax será empregada para notificar quando estiver for feita uma nova postagem de artigo.

## **Usuários:**
* Admin: Poderá excluir qualquer artigo e terá acesso a um painel de administração.
* Editores: Podem editar apenas seus próprios artigos.
* O cadastro de usuários será feito pelo admin, que criará a conta e a enviará para o usuário.
* Editores logados poderão publicar, editar ou excluir seus próprios artigos.