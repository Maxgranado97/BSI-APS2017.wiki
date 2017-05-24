DESCRIÇÃO

Efetuar cadastro de Responsáveis acadêmicos no sistema

ATORES

1. Secretária

PRÉ-CONDIÇÕES

Ter executado o CDU [Cadastrar Alunos](Cadastrar-Alunos)

FLUXO PRINCIPAL

1. Acessar o Link "Cadastro de Responsáveis Acadêmicos"
2. Sistema mostra consulta de responsáveis já cadastrados (nome, CPF, Aluno), onde a visualização pode ser filtrada.
3. Usuário clica no botão "Cadastrar novo"
4. Sistema abre tela de cadastro (Conforme protótipo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Valida as regras de negócio
8. Sistema exibe mensagem "Informação salva com sucesso"

FLUXOS ALTERNATIVOS

Alternativa ao passo 7

1. Usuário não preenche o nome do responsável
2. Valida RN1
3. Sistema exibe mensagem "Nome do responsável não pode estar em branco"
4. Usuário preenche incorretamente o CPF
5. Valida RN2
6. Sistema exibe mensagem "CPF Inválido"
7. Usuário preenche incorretamente a data de nascimento
8. Valida RN3
9. Sistema exibe mensagem "Data inválida"
10. Usuário não preenche o endereço
11. Valida RN5
12. Sistema exibe mensagem "Endereço não pode estar em branco"

ESTRUTURAS DE DADOS

{Responsável}

1. Nome
2. CPF
3. Data de nascimento
4. Endereço
5. Aluno

REGRAS DE NEGÓCIO

RN1 - Nome do responsável é obrigatório

RN2 - CPF do responsável deve conter somente números e deve conter 11 caracteres

RN3 - Data de nascimento não pode ser maior que a data atual

RN4 - O endereço não pode estar em branco