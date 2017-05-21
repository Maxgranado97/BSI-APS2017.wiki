DESCRIÇÃO

Efetuar cadastro de Alunos no sistema

ATORES

1. Secretária

PRÉ-CONDIÇÕES

1. Ter executado o CDU [Cadastrar Responsáveis Acadêmicos](Cadastrar-Responsáveis-Acadêmicos)
1. Ter executado o CDU [Cadastrar Turmas](Cadastrar-Turmas)
1. Ter executado o CDU [Cadastrar Curso](Cadastrar-Curso)

FLUXO PRINCIPAL

1. Acessar o Link "Cadastro de Alunos"
2. Sistema mostra consulta de alunos já cadastrados (Matrícula, nome, curso e turma), onde a visualização pode ser filtrada.
3. Usuário clica no botão "Cadastrar novo"
4. Sistema abre tela de cadastro (Conforme protótipo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Valida as regras de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

FLUXOS ALTERNATIVOS

Alternativa ao passo 7

1. Usuário não preenche o nome do aluno
2. Valida RN1
3. Sistema exibe mensagem "Nome do aluno não pode estar em branco"
4. Usuário preenche incorretamente o CPF
5. Valida RN2
6. Sistema exibe mensagem "CPF Inválido"

Alternativa ao passo 2 - {Passo 2}

{Passo 1}
{Passo 2}
{Passo 3}
ESTRUTURAS DE DADOS

**Aluno**

1. Matrícula
2. Nome
3. CPF
4. 

{Ano}
{Sala}
{Disciplina}
[Curso](Cadastrar-Curso)
REGRAS DE NEGÓCIO

{Regra 1}
{Regra 2}
{Regra 3}