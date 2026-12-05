![Logótipo da Universidade Lusófona](images/image1.png)

# Guião para inclusão do TFC na github do DEISI

## Nota prévia

Todos os anos é criada uma nova organização no github para gerir os repositórios dos TFCs respeitantes a esse ano
letivo. Ao longo deste documento é referida uma organização genérica (**\<DEISI-ULHT-TFC-YYYY\>**) que deve ser
substituída pela organização relativa ao ano letivo em causa.

Por exemplo, em 2022/23:  
**\<DEISI-ULHT-TFC-YYYY\>** deve ser substituído por https\://github.com/DEISI-ULHT-TFC-2022-23

Em 2023/24 seria:  
https\://github.com/DEISI-ULHT-TFC-2023-24  
etc…

## Introdução

O regulamento de Trabalho Final de Curso indica que, quer na Avaliação Intercalar, 2º semestre quer na Avaliação Final,
os alunos devem disponibilizar versão funcional do projeto através de repositório Git.

Foi criada uma organização no github onde estarão os repositórios de todos os TFCs do ano letivo atual \- *
*\<DEISI-ULHT-TFC-YYYY\>**. Não se pretende que os alunos criem os seus repositórios nesta organização, mas sim que
façam um fork dos seus repositórios pessoais para esta organização. Desta forma, os alunos mantêm o controlo dos seus
próprios repositórios, podendo inclusivamente evoluí-los posteriormente, usá-los para divulgação, etc.

Os forks na organização do DEISI permitem centralizar, num único sítio, cópias dos vários projetos desenvolvidos no
âmbito da unidade curricular de Trabalho Final de Curso, com vários objetivos:

- Permitir que os elementos do júri tenham automaticamente acesso aos repositórios dos trabalhos que estão a avaliar
- Constituir-se como arquivo de trabalhos finais de curso para consultas futuras

## Passos a seguir para criar o fork na organização \<DEISI-ULHT-TFC-YYYY\>

### Passo 1

Primeiro é necessário que os alunos envolvidos no projeto (nomeadamente o aluno que é dono do repositório) esteja
registado como membro da organização **\<DEISI-ULHT-TFC-YYYY\>**. Para tal, deverão já ter preenchido o formulário
enviado para o efeito (link: [https://forms.gle/zFRnS1R9gJcMyZ4c7](https://forms.gle/zFRnS1R9gJcMyZ4c7)).  
Para verificarem se já são membros dessa organização, deverão aceder a **\<DEISI-ULHT-TFC-YYYY\>** e ver um ecrã
semelhante a este (o ano está desatualizado):  
![Página da organização DEISI-ULHT-TFC no GitHub vista por um membro, com o botão Create a new repository e a lista de membros](images/image2.png)

Caso não tenham acesso, o ecrã será semelhante a este:

![Página da organização no GitHub vista por quem não é membro, com a mensagem This organization has no public repositories](images/image3.png)

### Passo 2

O aluno que é “dono” do repositório, deve aceder ao seu repositório e fazer o fork, através deste botão:

![Página de um repositório no GitHub, com uma seta a apontar para o botão Fork no canto superior direito](images/image4.png)

### Passo 3

No ecrã seguinte, deverá escolher para qual organização é que quer fazer fork (neste caso, para a organização *
*\<DEISI-ULHT-TFC-YYYY\>**, e indicar o nome com que vai ficar o repositório forked (pode ser diferente do nome
original). O nome deve respeitar a convenção:  
TFC-\<ID\>-\<Nome\>. Por exemplo: TFC-DEISI12345-Calculadora-Inteligente. **Atenção que a figura é um exemplo para o ano
2021-22, devem atualizar para o ano atual.**

![Ecrã Create a new fork no GitHub, com a organização DEISI-ULHT-TFC escolhida como Owner e o nome TFC-DEISI12345-Calculadora-Inteligente no campo Repository name](images/image5.png)

### Passo 4

Se tudo tiver corrido bem, deverá existir agora um fork do repositório neste endereço:  
**\<DEISI-ULHT-TFC-YYYY\>**[/TFC-](https://github.com/DEISI-ULHT-TFC-2022-23/TFC-)\<ID\>-\<NOME\>

Nesse repositório, deverá agora ser dada permissão aos professores para acederem ao mesmo. Para tal, deve escolher a
opção Settings:

![Página do repositório forked no GitHub, com uma seta a apontar para o separador Settings](images/image6.png)

De seguida, escolher a opção “Collaborators and teams”:

![Menu lateral das definições do repositório, com uma seta a apontar para a opção Collaborators and teams](images/image7.png)

Clicar no botão “Add teams”:

![Secção Manage access das definições do repositório, com uma seta a apontar para o botão Add teams](images/image8.png)

Escrever “professores” na caixa que aparece. Em princípio, deverá aparecer uma caixa abaixo com a indicação *
*\<DEISI-ULHT-TFC-YYYY\>**/professores. Escolher essa caixa.

![Janela Add teams com professores escrito na caixa de pesquisa e a equipa DEISI-ULHT-TFC/professores sugerida por baixo](images/image9.png)

Finalmente, deve aparecer este ecrã, onde é possível definir as permissões que a equipa de professores terá sobre o
repositório. Deixar em “Read” apenas e selecionar o botão “Add **\<DEISI-ULHT-TFC-YYYY\>**/professores to this
repository”:

![Janela Add teams com a equipa professores selecionada, o papel Read escolhido e o botão para adicionar a equipa ao repositório](images/image10.png)

Isto termina o processo.

## Registo do repositório na plataforma de TFCs

Quando submeterem o relatório na plataforma, terão também disponível um campo no qual devem colocar o endereço do
repositório que foi forked:   
![Formulário de submissão da plataforma de TFCs, com os campos para o ficheiro do relatório, o link do fork no GitHub e o link do vídeo de demonstração no YouTube](images/image11.png)

## Perguntas frequentes

### Após fazer o fork, fiz mais commits no repositório original. Como posso atualizar também o fork?

Basta aceder ao repositório forked e usar o botão “Fetch upstream”.

![Repositório forked com a mensagem This branch is 1 commit behind e uma seta a apontar para o botão Fetch upstream](images/image12.png)
