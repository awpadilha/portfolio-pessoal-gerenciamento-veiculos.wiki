## US01 – Cadastro de veículo

## Caso de Teste CT01 – Cadastro de novo veículo

Pré-condição: Sistema carregado, sem o veículo de teste na memória.

**Passos:**

- Preencher Placa, Modelo, Marca e Ano de Fabricação.

- Clicar em Salvar.

**Resultado Esperado:**

- Veículo é salvo na memória.

- Aparece na lista de veículos cadastrados.

US02 – Validação de placa

Caso de Teste CT02 – Tentativa de cadastro com placa já existente

Pré-condição: Ter um veículo já cadastrado com a placa “ABC-1234”.

Passos:

Preencher os campos com a placa “ABC-1234” e outros dados quaisquer.

Clicar em Salvar.

Resultado Esperado:

Sistema exibe mensagem de erro informando que a placa já está cadastrada.

Veículo não é salvo novamente.

US03 – Edição de veículo

Caso de Teste CT03 – Edição de informações de um veículo existente

Pré-condição: Ter um veículo cadastrado.

Passos:

Selecionar o veículo na lista.

Alterar o Modelo, Marca ou Ano de Fabricação.

Clicar em Salvar ou Atualizar.

Resultado Esperado:

Dados do veículo são atualizados na lista.

Nenhum outro veículo é afetado.

US04 – Exclusão de veículo

Caso de Teste CT04 – Exclusão de veículo

Pré-condição: Ter pelo menos um veículo cadastrado.

Passos:

Selecionar o veículo na lista.

Clicar em Excluir.

Confirmar a exclusão quando solicitado.

Resultado Esperado:

Veículo é removido da lista.

Lista é atualizada automaticamente.

US05 – Consulta de veículo

Caso de Teste CT05 – Pesquisa por placa

Pré-condição: Ter pelo menos dois veículos cadastrados com placas diferentes.

Passos:

Informar uma placa existente no campo de pesquisa.

Executar a busca.

Resultado Esperado:

Apenas o veículo com a placa informada é exibido.

Caso de Teste CT06 – Pesquisa por modelo

Pré-condição: Ter pelo menos dois veículos cadastrados com modelos diferentes.

Passos:

Informar um modelo existente no campo de pesquisa.

Executar a busca.

Resultado Esperado:

Apenas veículos com o modelo informado são exibidos.

Caso de Teste CT07 – Pesquisa por marca

Pré-condição: Ter pelo menos dois veículos cadastrados com marcas diferentes.

Passos:

Informar uma marca existente no campo de pesquisa.

Executar a busca.

Resultado Esperado:

Apenas veículos com a marca informada são exibidos.

US06 – Listagem de veículos

Caso de Teste CT08 – Listagem inicial

Pré-condição: Ter pelo menos três veículos cadastrados na memória.

Passos:

Abrir a aplicação.

Resultado Esperado:

Todos os veículos cadastrados aparecem na lista com Placa, Modelo, Marca e Ano.

Caso de Teste CT09 – Lista atualizada após exclusão

Pré-condição: Ter pelo menos dois veículos cadastrados.

Passos:

Excluir um veículo.

Resultado Esperado:

Lista é atualizada automaticamente e não mostra mais o veículo excluído.