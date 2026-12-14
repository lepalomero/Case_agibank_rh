# Dados e automação de RH
Desafio Técnico Agibank · Letícia Palomero Rodrigues

## Índice
* [Resumo](#resumo)
* [Estrutura do repositório](#estrutura-do-repositório)
* [Execução do projeto](#execução-do-projeto)
* [Principais decisões tomadas](#principais-decisões-tomadas)
* [Definição de status](#definição-de-status)
* [Comparação entre sistemas](#comparação-entre-sistemas)
* [Técnicas e tecnologias utilizadas](#técnicas-e-tecnologias-utilizadas)
* [Principais dificuldades](#principais-dificuldades)
* [Limitações](#limitações)
* [Evolução proposta: dashboard](#evolução-proposta-dashboard)
* [Uso de IA](#uso-de-ia)
* [Acesso ao projeto](#acesso-ao-projeto)
* [Autora](#autora)

## Resumo
O projeto consiste no desenvolvimento de uma solução para automatizar a conferência de dados cadastrais de novos colaboradores, com foco na validação de endereços e na redução do retrabalho. Foram implementadas duas abordagens complementares de validação do CEP: integração com a API ViaCEP e automação de processos robóticos (RPA) no site consultecep.com.br.

Foram analisados os dados de 64 colaboradores (dados fictícios), dos quais resultaram 22 CEPs únicos e válidos, consultados uma única vez em cada via. Os resultados das duas fontes são comparados e cada colaborador recebe um único status (`PENDENTE`, `ERRO_CONSULTA`, `VERIFICAR` ou `OK`), acompanhado de um motivo em linguagem simples, no arquivo `resultado_final.xlsx`.

## Estrutura do repositório
```
Case_agibank_rh/
├── pre_proc.ipynb            # Etapa 1: leitura, padronização e deduplicação
├── api_e_rpa.ipynb           # funções consulta_api e consulta_rpa
├── tabelas_api_rpa.ipynb     # lotes: consulta cada CEP único por API e por RPA
├── tabela_final.ipynb        # comparação, status, motivo e geração do Excel
├── resultado_final.xlsx      # entrega final
├── README.md
└── .gitignore
```
Gerados na execução (fora do repositório, por conterem dados de colaboradores): `colaboradores_padronizado.csv`, `tab_api.csv`, `tab_rpa.csv`.

## Execução do projeto

**Requisitos**
- Python 
- Google Chrome instalado (o Selenium baixa o driver automaticamente)
- Bibliotecas: `pip install pandas openpyxl requests selenium`
- Planilha de entrada (`colaboradores_entrada.xlsx`) na mesma pasta dos notebooks

**Ordem de execução** (cada notebook usa os arquivos gerados pelo anterior; em cada um, usar *Restart* e *Run All*)

| Ordem | Notebook | O que faz | Entrada | Saída |
|---|---|---|---|---|
| 1 | `pre_proc.ipynb` | Lê, padroniza e deduplica | `colaboradores_entrada.xlsx` | `colaboradores_padronizado.csv` |
| 2 | `api_e_rpa.ipynb` | Define as funções de consulta por API e por RPA (carregado pelo notebook seguinte) | — | — |
| 3 | `tabelas_api_rpa.ipynb` | Consulta cada CEP único e válido por API e por RPA, em lote, com retomada | `colaboradores_padronizado.csv` | `tab_api.csv`, `tab_rpa.csv` |
| 4 | `tabela_final.ipynb` | Compara as fontes, aplica as regras de status, gera o motivo e o Excel | `tab_api.csv`, `tab_rpa.csv`, `colaboradores_padronizado.csv` | `resultado_final.xlsx` |

**Observações**
- Na etapa de RPA, uma janela do Chrome abre e faz as consultas sozinha. Ela não deve ser fechada nem manipulada durante a execução.
- O lote é reexecutável: se `tab_api.csv` ou `tab_rpa.csv` já existirem, os CEPs consultados são pulados e só os que deram `ERRO` são refeitos. Para uma execução do zero, apagar esses arquivos.
- O `resultado_final.xlsx` não pode estar aberto no Excel durante a execução do último notebook.

## Principais decisões tomadas

### 1. Pré-processamento
| Tema | Decisão | Motivo |
|---|---|---|
| Leitura do CEP | Lido como texto | Evita perder zeros à esquerda |
| Nome | Remove espaços no início, no fim e duplicados | Evita que variações de espaço escondam duplicatas |
| Data de admissão | Convertida para `AAAA-MM-DD`; ausente ou inválida gera apenas aviso | O case não inclui a data nas regras de `PENDENTE`, e ela não interfere na validação do CEP |
| CEP | Mantidos só os dígitos, formato `00000-000`, em coluna nova `CEP_Normalizado`; o CEP original é preservado | O case exige `CEP_Normalizado`, e manter o original permite explicar o que foi alterado |
| CEP com letras ou tamanho diferente de 8 dígitos | Marcado como inválido, sem tentativa de correção automática `[ajustar se o zfill foi mantido]` | Corrigir seria um palpite que poderia gerar um CEP de outro endereço |
| Avisos e flags | Coluna `Avisos` (texto para leitura) e flags `nome_ausente`, `cep_ausente`, `cep_invalido` (para as regras) | Separa o que é informativo do que bloqueia a conferência |
| Duplicatas | Duplicata exata (mesmo nome, data e CEP) é removida; mesmo nome com data e/ou CEP diferentes é mantido e sinalizado | Com dados diferentes não é possível saber qual registro está certo (pode ser a mesma pessoa ou homônimos) |
| CEPs repetidos entre pessoas | Cada CEP único é consultado uma vez e o resultado volta para todos os colaboradores | Menos consultas e resultado consistente |

### 2. Construção das funções `consulta_api` e `consulta_rpa`
- **Formato de retorno único** nas duas funções: `CEP`, `Logradouro`, `Bairro`, `Cidade`, `UF`, `Resultado`, `Detalhe_Erro`, `Data_Consulta`. `Resultado` só assume `ENCONTRADO`, `NAO_ENCONTRADO` ou `ERRO`, o que permite comparar as duas fontes diretamente.
- **Nada derruba o lote:** toda falha técnica (timeout, resposta inválida, elemento ausente) é registrada como `ERRO` com o motivo, e o laço segue para o próximo CEP.
- **Proteção de tamanho:** CEP sem 8 dígitos não é consultado e retorna `ERRO`.
- **API (ViaCEP):** `requests` com timeout. CEP inexistente (`{"erro": true}`) é `NAO_ENCONTRADO`; status HTTP diferente de 200 ou resposta fora do padrão é `ERRO`.
- **RPA (Selenium):** a página de busca é aberta a cada CEP, para nunca ler um resultado antigo. O código espera um entre três estados (resultado encontrado, "CEP não encontrado" ou aviso de formato), lê os valores pelos rótulos da página (`<dt>`/`<dd>`, e não por classes de estilo, que mudam com mais frequência) e confere se o CEP lido é o mesmo que foi consultado. O navegador é aberto uma vez, fora da função, e fechado ao final.
- **Lote com retomada:** os resultados são gravados em CSV a cada N consultas, e uma execução interrompida continua de onde parou.

### 3. Comparação e regras de status
- Os textos são normalizados (minúsculas, sem acento, espaços ajustados) antes da comparação de `Logradouro`, `Bairro`, `Cidade` e `UF`.
- Campo preenchido em apenas uma das fontes não é tratado como divergência, mas gera um aviso no motivo.
- O endereço final usa a API e, quando algum campo estiver vazio, o valor da RPA.
- A comparação é feita por CEP (22 linhas) e depois ligada aos colaboradores, de modo que o número de linhas final é igual ao da base padronizada.

## Definição de status
| Ordem | Status | Quando se aplica | Exemplo de motivo |
|---|---|---|---|
| 1 | **PENDENTE** | Nome ausente, CEP ausente ou CEP com formato inválido. Não é consultado. | "CEP ausente" |
| 2 | **ERRO_CONSULTA** | Falha técnica (`Resultado == ERRO`) na API ou na RPA | "Falha técnica na consulta (API: ERRO; RPA: ENCONTRADO)" |
| 3 | **VERIFICAR** | CEP não localizado, ou divergência entre as fontes | "CEP não localizado na API nem na RPA" |
| 4 | **OK** | Dados completos e conferência consistente nas duas vias | "CEP localizado, com dados iguais nas duas fontes" |

Os status são aplicados nesta ordem; o primeiro que se aplica define o status do registro.

## Comparação entre sistemas

| Concordância API x RPA (CEPs únicos) | Quantidade |
|---|---|
| Ambas ENCONTRADO | 19 |
| Ambas NAO_ENCONTRADO | 3 |
| Divergência de resultado | 0 |
| Total consultado | 22 |

| Método | Tempo médio por CEP | Tempo total (`5` CEPs) |
|---|---|---|
| API (ViaCEP) | `2,75s` | `0,69s` |
| RPA (ConsultaCEP) | `5,29s` | `1.76s` |


## Técnicas e tecnologias utilizadas

| Tecnologia | Uso no projeto | Por que foi escolhida |
|---|---|---|
| Python | Linguagem principal | Padrão para dados e automação |
| pandas | Leitura, padronização, deduplicação, junção e regras de status | Manipulação de tabelas simples e legível |
| Jupyter / VS Code | Desenvolvimento em notebooks | Execução e documentação por etapas |
| requests | Consulta à API ViaCEP | Simples, padrão para HTTP, com timeout |
| Selenium + Chrome | RPA no site consultecep.com.br | Ampla documentação, driver baixado automaticamente |
| openpyxl | Geração do `resultado_final.xlsx` formatado | Cabeçalho, filtros, larguras e cores por status |
| ViaCEP | Fonte 1 (API) | Gratuita, sem chave, retorna JSON |
| consultecep.com.br | Fonte 2 (RPA) | Exigida pelo case |
| Git / GitHub | Versionamento e entrega | Código e resultado acessíveis ao avaliador |

## Principais dificuldades
Durante a implementação, as principais dificuldades foram:

- **Sessão do navegador na RPA.** Um objeto de espera (`WebDriverWait`) criado fora da função ficava preso a uma janela antiga do Chrome, enquanto a função usava outra. O resultado era `TimeoutException` ou `InvalidSessionIdException` em todos os CEPs. Foi resolvido criando a espera dentro da função, a partir do navegador recebido por parâmetro, e mantendo uma única definição da função em todo o projeto.
- **Diagnóstico de falhas na RPA.** As mensagens de erro do Selenium não diziam em que passo a falha ocorria. Foram feitos testes passo a passo com um CEP e, depois, a mensagem de erro passou a registrar a etapa.
- **Troca de página após a busca.** O site abre uma nova página com o resultado, e a leitura imediata podia falhar. A leitura passou a esperar o elemento aparecer.
- **Formato de data.** A gravação do CSV com o formato de data do Excel produziu o texto literal `YYYY-MM-DD` em vez da data. Foi corrigido gravando a data como texto com o formato do Python (`%Y-%m-%d`).
- **Arquivo aberto durante a gravação.** O `resultado_final.xlsx` aberto no Excel impedia a nova gravação (`PermissionError`).
- **Notebooks separados.** Funções definidas em um notebook não existem em outro, o que exigiu reorganizar onde cada definição fica.

## Limitações
- A base utilizada tem 64 colaboradores e apenas 22 CEPs únicos, e as duas fontes usam dados dos Correios. Por isso não houve nenhuma divergência de resultado entre API e RPA, e a lógica de divergência não foi validada com casos reais. A concordância mostra consistência entre as fontes, não verificação independente de que o CEP pertence ao colaborador.
- A RPA depende do layout do site: uma mudança nos rótulos da página exige ajustar a leitura.
- A RPA é bem mais lenta que a API, e o consumo de tempo cresce com o número de CEPs únicos.
- A conferência valida a existência e a consistência do CEP, mas não se o endereço informado pelo colaborador corresponde ao CEP, pois a planilha não contém outros campos de endereço para cruzamento.

## Evolução proposta: dashboard
**Objetivo.** Tornar o resultado da conferência visual para a equipe de RH, em poucos segundos, e permitir atualizar o painel a cada nova execução. *Status: planejado, ainda não implementado.*

**Ferramenta.** Power BI Desktop, com o `resultado_final.xlsx` (aba `Resultado`) como fonte. O Power BI lê apenas os dados; a formatação do Excel não é necessária para ele.

**Página única, com:**
- Indicadores: total de colaboradores, quantidade por status e percentual de `OK`.
- Gráfico de barras com a contagem por status, nas mesmas cores da planilha (verde `OK`, amarelo `VERIFICAR`, laranja `PENDENTE`, vermelho `ERRO_CONSULTA`).
- Principais motivos (`Motivo_Conferencia`), para mostrar onde a equipe precisa agir.
- Concordância entre API e RPA (a tabela cruzada dos resultados).
- Tabela filtrável com as pendências (nome, CEP, status e motivo), que é o que a equipe usa no dia a dia.



## Uso de IA
| Ferramenta | Para que foi usada | Como foi validado |
|---|---|---|
| Claude | Estrutura das etapas, revisão de código, diagnóstico de erros, apoio ao README | Testes com CEPs conhecidos, conferência do xlsx, leitura do resultado e ajuste manual do código |

As decisões de tratamento, as regras de status e a escolha das ferramentas foram tomadas por mim; a IA foi usada como apoio para estruturar o raciocínio, revisar trechos de código e diagnosticar erros. Todo código sugerido foi executado e conferido antes de ser incorporado.

## Acesso ao projeto
- Repositório: `[link do GitHub]`
- Para executar: clonar o repositório, instalar as bibliotecas da seção [Execução do projeto](#execução-do-projeto) e seguir a ordem dos notebooks.
- Dados: a planilha de entrada contém apenas dados fictícios fornecidos pelo case.

## Autora
Letícia Palomero Rodrigues
