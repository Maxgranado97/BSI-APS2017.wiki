DESCRIÇÃO

 Efetuar cadastro de turmas no sistema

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
7. Valida as regras de negócio
8. Sistema exibe mensagem "Informação salva com sucesso"

FLUXOS ALTERNATIVOS

## Alternativa ao passo 7
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma não pode estar em branco"

ESTRUTURAS DE DADOS

**Turma**

1. Nome
2. Ano
3. Sala
4. [Disciplina](Cadastrar-Disciplina)
5. [Curso](Cadastrar-Curso)

##REGRAS DE NEGÓCIO

RN1 - Nome da turma não pode estar em branco