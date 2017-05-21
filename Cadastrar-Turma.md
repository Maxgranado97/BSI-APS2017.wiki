DESCRIÇÃO

{Efetuar cadastro de turmas no sistema}

ATORES

1. Secretária

### PRÉ-CONDIÇÕES

1. Ter executado CDU [Cadastrar Curso](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)

FLUXO PRINCIPAL

1. Acessar o Link "Cadastro de Turmas"
2. Sistema mostra consulta de turmas já cadastradas (Nome, ano, curso, disciplina)
3. Usuário clica no botão "Cadastrar novo"
4. Sistema abre tela de cadastro (Conforme protótipo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Valida as regras de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

FLUXOS ALTERNATIVOS

## Alternativa ao passo 7
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"
{Passo 1}
{Passo 2}
{Passo 3}
Alternativa ao passo 2 - {Passo 2}

{Passo 1}
{Passo 2}
{Passo 3}
ESTRUTURAS DE DADOS

**Turma**

Nome}
{Ano}
{Sala}
{Disciplina}
[Curso](Cadastrar-Curso)
##REGRAS DE NEGÓCIO
Regra 1
{Regra 2}
{Regra 3}