# **Plano e Estratégia de Testes Adaptada**

Baseado na ISO-29119-3. 

## 1. Épico e Estimativa Geral de Esforço em Testes

Definir aqui.

## 2. User Stories e Estimativa de Esforço em Testes

### US01 – Cadastro de veículo

- Como usuário, quero cadastrar um veículo informando placa, modelo, marca e ano de fabricação para manter um registro organizado dos meus veículos |  8

_Critérios de Aceitação:_

- O sistema deve permitir informar placa, modelo, marca e ano de fabricação.

- Ao salvar, os dados devem ser mantidos em memória (sem banco de dados).

ID	Descrição	                                                                                                                          Esforço 8
US01    Como usuário, quero cadastrar um veículo informando placa, modelo, marca e ano de fabricação para manter um registro organizado dos meus veículos
### US02 – Validação de placa

Como usuário, quero ser alertado caso a placa informada já esteja cadastrada para evitar registros duplicados.

Critérios de Aceitação:

Antes de salvar, o sistema verifica se a placa já existe.

Caso exista, exibir mensagem de erro e não salvar o novo registro.

### US03 – Edição de veículo

Como usuário, quero editar as informações de um veículo já cadastrado para corrigir erros ou atualizar dados.

Critérios de Aceitação:

Permitir alterar modelo, marca e ano de fabricação.

Placa não deve ser alterada (ou se alterada, aplicar validação de duplicidade).

### US04 – Exclusão de veículo

Como usuário, quero excluir um veículo do cadastro para remover registros que não são mais necessários.

Critérios de Aceitação:

O sistema deve solicitar confirmação antes da exclusão.

Após excluir, a lista de veículos deve ser atualizada automaticamente.

### US05 – Consulta de veículo

Como usuário, quero pesquisar veículos cadastrados por placa, modelo ou marca para encontrar rapidamente o registro desejado.

Critérios de Aceitação:

O sistema deve permitir filtrar por placa, modelo ou marca.

O resultado deve ser exibido na mesma página.

### US06 – Listagem de veículos

Como usuário, quero visualizar uma lista com todos os veículos cadastrados para acompanhar e gerenciar o inventário de forma prática.

Critérios de Aceitação:

A listagem deve ser atualizada automaticamente após inclusões, edições ou exclusões.

Deve mostrar placa, modelo, marca e ano de fabricação.

Código	Descrição	Esforço
		

## 3. Condições de Teste e Camadas

Definir aqui.

Código da US: Descrição da US

ID	Condição	Resultado Esperado	Camada
			

Código da US: Descrição da US

ID	Condição	Resultado Esperado	Camada
			

Código da US: Descrição da US

ID	Condição	Resultado Esperado	Camada
			

## 4. Missões de Teste Exploratório

Definir aqui.

    • Missão 1 aqui

## 5. Testes Não-Funcionais

Definir aqui.

Tipo	Teste	Resultado Esperado
		


## 6. Automação de Testes

Definir aqui.

ID	Condição	Resultado Esperado	Camada
			

## 7. Mapeamento dos Dados de Teste

Definir aqui.

Dado	Tipo	Responsável	Status
			

## 8. Defeitos Conhecidos

Definir aqui.

ID	Defeito	Camada
		



