# *Dados e automação de RH*
 *Desafio Técnico Agibank - Letícia Palomero Rodrigues* 

## Índice
* [Resumo](##resumo)
* [Estrutura Repositório](##estrutura-repositório)
* [Técnicas e Tecnologias Utilizadas](##técnicas-e-tecnologias-utilizadas)
* [Acesso ao Projeto](##acesso-ao-projeto)
* [Autores](##autores)

## Resumo
Projeto de Validação de CEPs de novos colaboradores via API (ViaCEP) e RPA (consultecep.com.br), com comparação entre sistemas e definição do status de cada sumbmissão de dados. 

64 colaboradores, 22 CEPs únicos válidos consultados, API e RPA concoraram nas 22 aplicações. 

## Estrutura Repositório
Case_agibank_rh/
├── pre_proc.ipynb            
├── tabelas_api_rpa.ipynb          
├── tabela_final.ipynb          
├── resultado_final.xlsx      
├── README.md                
├── .gitignore                


Gerados na execução (fora do repositório): `colaboradores_padronizado.csv`, `tab_api.csv`, `tab_rpa.csv`.

## Execução projeto 
| Ordem | Notebook | O que faz | Entrada | Saída |
|---|---|---|---|---|
| 1 | `pre_proc.ipynb` | Lê, padroniza e deduplica | `[planilha_entrada].xlsx` | `colaboradores_padronizado.csv` |
| 2 | `api_e_rpa.ipynb` | Consulta cada CEP único e válido por API e por RPA | `colaboradores_padronizado.csv` | `tab_api.csv`, `tab_rpa.csv` |
| 3 | `comparacao.ipynb` | Compara as fontes, aplica as regras de status, gera o motivo e o Excel | CSVs anteriores | `resultado_final.xlsx` |


## Técnicas e Tecnologias Utilizadas 

| Tecnologia | Uso no projeto | Por que foi escolhida |
|---|---|---|
| Python `[versão]` | Linguagem principal | Padrão para dados e automação |
| pandas | Leitura, padronização, deduplicação, junção e regras de status | Manipulação de tabelas simples e legível |
| Jupyter / VS Code | Desenvolvimento em notebooks | Execução e documentação por etapas |
| requests | Consulta à API ViaCEP | Simples, padrão para HTTP, com timeout |
| Selenium + Chrome | RPA no site consultecep.com.br | Ampla documentação, driver baixado automaticamente |
| openpyxl | Geração do `resultado_final.xlsx` formatado | Cabeçalho, filtros, larguras e cores por status |
| ViaCEP | Fonte 1 (API) | Gratuita, sem chave, retorna JSON |
| consultecep.com.br | Fonte 2 (RPA) | Exigida pelo case |
| Git / GitHub | Versionamento e entrega | Código e resultado acessíveis ao avaliador |


## Definição de status 
| Ordem | Status | Quando se aplica | Exemplo de motivo |
|---|---|---|---|
| 1 | **PENDENTE** | Nome ausente, CEP ausente ou CEP com formato inválido. Não é consultado. | "CEP ausente" |
| 2 | **ERRO_CONSULTA** | Falha técnica (`Resultado == ERRO`) na API ou na RPA | "Falha técnica na RPA" |
| 3 | **VERIFICAR** | CEP não localizado, ou divergência entre as fontes | "CEP não localizado nas duas fontes" |
| 4 | **OK** | Dados completos e conferência consistente nas duas vias | "Dados conferidos e consistentes" |

Os status são aplicados nesta ordem; o primeiro que se aplica define o status do registro.


## Comparação sistemas 
| Método | Tempo médio por CEP | Tempo total (`[N]` CEPs) |
|---|---|---|
| API (ViaCEP) | `[s]` | `[s]` |
| RPA (ConsultaCEP) | `[s]` | `[s]` |
| Manual | `[s]` | `[s]` |


## Uso de IA 
| Ferramenta | Para que foi usada | Como foi validado |
|---|---|---|
| Claude | Estrutura das etapas, revisão de código, diagnóstico de erros, apoio ao README | Testes com CEPs conhecidos, conferência do xlsx, leitura do resultado e ajuste manual do código |
## Acesso ao Projeto 
## Autores



