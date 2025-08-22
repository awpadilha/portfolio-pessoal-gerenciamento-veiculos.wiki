# **Plano e Estratégia de Testes Adaptada**

Baseado na ISO-29119-3. 

## 1. Épico e Estimativa Geral de Esforço em Testes

Épico: Gerenciamento de Veículos  

Estimativa: 8h

## 2. User Stories e Estimativa de Esforço em Testes

| ID   | User Story (Condição) | Esforço |
|------|------------------------|---------|
| US01 | Como usuário, quero cadastrar um veículo com placa, modelo, marca e ano para manter registros organizados | 6 |
| US02 | Como usuário, quero ser alertado se a placa já estiver cadastrada para evitar duplicidade | 7 |
| US03 | Como usuário, quero editar dados de um veículo para corrigir ou atualizar informações | 7 |
| US04 | Como usuário, quero excluir um veículo para remover registros desnecessários | 5 |
| US05 | Como usuário, quero pesquisar veículos por placa, modelo ou marca para localizar registros rapidamente | 7 |
| US06 | Como usuário, quero visualizar a lista de veículos para acompanhar e gerenciar o inventário | 7 |



	
## 3. Condições de Teste e Camadas

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|---------------------|--------|
| CT01 | Cadastrar um veículo informando placa, modelo, marca e ano de fabricação | O sistema deve permitir informar placa, modelo, marca e ano de fabricação. Ao salvar, os dados devem ser mantidos em memória (sem banco de dados). | Web |
| CT02 | Ser alertado caso a placa informada já esteja cadastrada | Antes de salvar, o sistema verifica se a placa já existe. Caso exista, exibir mensagem de erro e não salvar o novo registro. | Web |
| CT03 | Editar as informações de um veículo já cadastrado | Permitir alterar modelo, marca e ano de fabricação. Placa não deve ser alterada (ou se alterada, aplicar validação de duplicidade). | Web |
| CT04 | Excluir um veículo do cadastro | O sistema deve solicitar confirmação antes da exclusão. Após excluir, a lista de veículos deve ser atualizada automaticamente. | Web |
| CT05 | Pesquisar veículos cadastrados por placa, modelo ou marca | O sistema deve permitir filtrar por placa, modelo ou marca. O resultado deve ser exibido na mesma página. | Web |
| CT06 | Visualizar uma lista com todos os veículos cadastrados | A listagem deve ser atualizada automaticamente após inclusões, edições ou exclusões. Deve mostrar placa, modelo, marca e ano de fabricação. | Web |

---
			
## 4. Missões de Teste Exploratório

    • Acessar a página de login e entrar com credenciais válidas.
    • Acessar a página de login e entrar com credenciais inválidas.
    • Testar campo de usuário vazio e campo de senha vazio.
    • Testar login com caracteres especiais e muito longos.
    • Criação de novo cadastro incluindo formatos inválidos e caracteres especiais
    • Cadastrar placas duplicadas com mais letras que o normal
    • Cadastrar placas duplicadas com mais números que o normal
    • Tentar sair da tela principal durante o cadastro de um veículo
  
## 5. Testes Não-Funcionais

Serão realizados com K6 e implementados no futuro
		
## 6. Automação de Testes

| ID   | Condição | Resultado Esperado | Camada |
|------|----------|---------------------|--------|
| CT01 | Realzar login na plataforma com usuário válido e inválido | O sistema deve permitir informar placa, modelo, marca e ano de fabricação. Ao salvar, os dados devem ser mantidos em memória (sem banco de dados). | Web |
| CT02 | Cadastrar um veículo informando placa, modelo, marca e ano de fabricação | O sistema deve permitir informar placa, modelo, marca e ano de fabricação. Ao salvar, os dados devem ser mantidos em memória (sem banco de dados). | Web |
| CT03 | Excluir um veículo do cadastro | O sistema deve solicitar confirmação antes da exclusão. Após excluir, a lista de veículos deve ser atualizada automaticamente. | Web |
| CT04 | Pesquisar veículos cadastrados por placa, modelo ou marca | O sistema deve permitir filtrar por placa, modelo ou marca. O resultado deve ser exibido na mesma página. | Web |			

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|-------------|---------|
| usuário teste@teste.com \| senha: **123456** | Login válido | André Padilha | Disponível |
| usuário naoteste@teste.com \| senha: **123456** | Login inválido | André Padilha | Indisponível |


## 8. Defeitos Conhecidos

| ID     | Defeito | Camada |
|--------|---------|--------|
| DF001 | O sistema não edita as informações de um veículo já cadastrado | Web |
| DF002 | O sistema não exclui um veículo do cadastro | Web |

		



