DESCRIÇÃO

 Efetuar cadastro de disciplinas no sistema

ATORES

1. Secretária

PRÉ-CONDIÇÕES

FLUXO PRINCIPAL

1. Acessar o Link "Cadastro de Disciplinas"
2. Sistema mostra consulta de disciplinas já cadastradas
3. Usuário clica no botão "Cadastrar nova"
4. Sistema abre tela de cadastro (Conforme protótipo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Valida as regras de negócio
8. Sistema exibe mensagem "Informação salva com sucesso"

FLUXOS ALTERNATIVOS

## Alternativa ao passo 7
1. Usuário não preenche nome da disciplina
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da disciplina não pode estar em branco"

ESTRUTURAS DE DADOS

**Disciplina**

1. Nome

REGRAS DE NEGÓCIO

RN1 - Nome da disciplina não pode estar em branco