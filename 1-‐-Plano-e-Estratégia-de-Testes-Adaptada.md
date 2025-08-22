# **Plano e Estratégia de Testes Adaptada**

Baseado na ISO-29119-3. 

## 1. Épico e Estimativa Geral de Esforço em Testes

Épico: Gerenciamento de Veículos
Estimativa: 8h

## 2. User Stories e Estimativa de Esforço em Testes

**ID:** US01 – Cadastro de veículo

**Condição:** Como usuário, quero cadastrar um veículo informando placa, modelo, marca e ano de fabricação para manter um registro organizado dos meus veículos

**Esforço**: 6

---

**ID:** US02 – Validação de placa

**Condição:** Como usuário, quero ser alertado caso a placa informada já esteja cadastrada para evitar registros duplicados.

**Esforço**: 7

---

**ID:** US03 – Edição de veículo

**Condição:** Como usuário, quero editar as informações de um veículo já cadastrado para corrigir erros ou atualizar dados.

**Esforço**: 7

---

**ID:** US04 – Exclusão de veículo

**Condição:** Como usuário, quero excluir um veículo do cadastro para remover registros que não são mais necessários.

**Esforço**: 5

---

**ID:** US05 – Consulta de veículo

**Condição:** Como usuário, quero pesquisar veículos cadastrados por placa, modelo ou marca para encontrar rapidamente o registro desejado.

**Esforço**: 7

---

**ID:** US06 – Listagem de veículos

**Condição:** Como usuário, quero visualizar uma lista com todos os veículos cadastrados para acompanhar e gerenciar o inventário de forma prática.

**Esforço**: 7


	
## 3. Condições de Teste e Camadas

**ID:** CT01 – Cadastro de veículo

**Condição:** Cadastrar um veículo informando placa, modelo, marca e ano de fabricação para manter um registro organizado dos meus veículos

**Resultado Esperado:** O sistema deve permitir informar placa, modelo, marca e ano de fabricação. Ao salvar, os dados devem ser mantidos em memória (sem banco de dados).

**Camada**: Web

---

**ID:** CT02 – Validação de placa

**Condição:** Ser alertado caso a placa informada já esteja cadastrada para evitar registros duplicados.

**Resultado Esperado:** Antes de salvar, o sistema verifica se a placa já existe. Caso exista, exibir mensagem de erro e não salvar o novo registro.

**Camada**: Web

---

**ID:** CT03 – Edição de veículo

**Condição:** Editar as informações de um veículo já cadastrado para corrigir erros ou atualizar dados.

**Resultado Esperado:** Permitir alterar modelo, marca e ano de fabricação. Placa não deve ser alterada (ou se alterada, aplicar validação de duplicidade).

**Camada**: Web

---

**ID:** CT04 – Exclusão de veículo

**Condição:** Excluir um veículo do cadastro para remover registros que não são mais necessários.

**Resultado Esperado:** O sistema deve solicitar confirmação antes da exclusão. Após excluir, a lista de veículos deve ser atualizada automaticamente.

**Camada**: Web

---

**ID:** CT05 – Consulta de veículo

**Condição:** Pesquisar veículos cadastrados por placa, modelo ou marca para encontrar rapidamente o registro desejado.

**Resultado Esperado:** O sistema deve permitir filtrar por placa, modelo ou marca. O resultado deve ser exibido na mesma página.

**Camada**: Web

---

**ID:** CT06 – Listagem de veículos

**Condição:** Visualizar uma lista com todos os veículos cadastrados para acompanhar e gerenciar o inventário de forma prática.

**Resultado Esperado:** A listagem deve ser atualizada automaticamente após inclusões, edições ou exclusões. Deve mostrar placa, modelo, marca e ano de fabricação.

**Camada**: Web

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

Definir aqui.
'
Tipo	Teste	Resultado Esperado
		
## 6. Automação de Testes

Definir aqui.

ID	Condição	Resultado Esperado	Camada
			

## 7. Mapeamento dos Dados de Teste

**Dado:** usuário teste@teste.com | senha: 123456

**Tipo:** Login válido

**Responsável:** Analista de teste

**Status:** Disponível

---

**Dado:** usuário naoteste@teste.com | senha: 123456

**Tipo:** Login inválido

**Responsável:** Analista de teste

**Status:** Indisponível	

---	

## 8. Defeitos Conhecidos

Definir aqui.

ID	Defeito	Camada
		



