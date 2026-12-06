# Tendências dos produtos do sistema no Google Trends

Este repositório coleta os produtos ativos e inativos não deletados do Tem na Festa pela API do backend e consulta seus nomes no Google Trends. Para nomes iniciados com `Cento de` sem dados, tenta outra busca pelos sabores após o prefixo. Se houver vários sabores separados por `/`, vírgula ou `e`, consulta cada um e escolhe o de maior interesse relativo médio. O coletor não usa a planilha `aquisicao_alimentar_por_unidade_da_federacao.xls`; ela permanece apenas como arquivo histórico e não é incluída no pacote da Lambda.

## Fluxo de dados

1. A API do sistema devolve os produtos ativos e inativos não deletados (`id`, `nome`, `precoVenda` e `ativo`); a consulta não envia o filtro `ativos=true`.
2. O coletor consulta até três produtos por lote junto de duas referências comuns (padrão: `Brigadeiro` e `Brownie`) para obter séries na mesma escala, em São Paulo (`BR-SP`). A base de comparação é a média geométrica das referências configuradas. Elas não representam vendas nem concorrência. A configuração opcional `TNF_TRENDS_REFERENCIAS` aceita de dois a quatro termos separados por vírgula ou `|`; alterar os termos muda a base do índice e impede comparação direta com coletas antigas.
3. Se o nome completo começar com `Cento de` e não tiver série suficiente, uma segunda consulta tenta o nome do doce sem esse prefixo. Sabores separados por `/`, vírgula ou `e` são consultados individualmente; quando mais de um retorna dados, usa-se o de maior interesse relativo médio. O produto continua identificado pelo nome e ID originais; `termo_trends` guarda o termo escolhido. Se a alternativa funcionar, a coleta registra um aviso informativo e inclui o produto; só registra rejeição quando nenhuma alternativa encontra dados.
4. O índice `interesse_relativo_referencia` compara o interesse do produto com a média geométrica das referências comuns × 100. Ele ajuda a comparar os lotes, mas continua sendo um índice relativo do Trends, não volume absoluto de buscas.
5. O coletor grava o CSV bruto e as representações JSON Lines no layout bronze.
6. A infraestrutura cadastra as tabelas no Glue e consulta os dados pelo Athena.

Entre chamadas ao Google Trends, o coletor espera pelo menos 60 segundos. Ao receber uma falha, aguarda 60 ou 120 segundos (ou o tempo maior indicado por `Retry-After`) antes de tentar de novo. O intervalo reduz o risco de HTTP 429, mas não garante ausência de bloqueios: o limite da interface usada pelo `pytrends` não é publicado.

## Arquivos principais

- `script/tnf_tendencias.py`: coleta local e handler da Lambda.
- `script/script-tendencias-produtos-TNF.py`: entrada recomendada para a coleta local.
- `script/script-tratamento-TNF.py`: alias de compatibilidade que também executa a coleta dos produtos do sistema.
- `arquivos-gerados/`: saídas locais, ignoradas pelo Git.

## Execução local

Na raiz do projeto:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
cp .env.example .env
```

Preencha `TNF_API_URL`, `TNF_API_EMAIL` e `TNF_API_PASSWORD` no `.env`, com o backend disponível, e execute:

```bash
python ./script/script-tendencias-produtos-TNF.py
```

O arquivo bruto de conveniência será salvo em `arquivos-gerados/tendencias_produtos_sistema.csv`. O contrato bronze também grava:

```text
arquivos-gerados/datasets/tendencias_produtos/
├── bruto/env=local/data_coleta=AAAA-MM-DD/tendencias_produtos_sistema.csv
├── resumo/env=local/data_coleta=AAAA-MM-DD/resumo.jsonl
├── serie/env=local/data_coleta=AAAA-MM-DD/serie.jsonl
├── serie_semanal/env=local/data_coleta=AAAA-MM-DD/serie_semanal.jsonl
├── catalogo/env=local/data_coleta=AAAA-MM-DD/catalogo.jsonl
└── rejeicoes/env=local/data_coleta=AAAA-MM-DD/rejeicoes.jsonl
```

`catalogo.jsonl` contém todos os produtos, seu status ativo/inativo e o termo escolhido em `termo_trends`; se nenhuma alternativa retornar dados, registra as alternativas tentadas. `serie.jsonl` e `resumo.jsonl` incluem `produto_ativo`, o termo que retornou dados, o termo de referência e as métricas relativas para os produtos com dados; itens sem dados no Trends ficam nas rejeições como aviso, mas continuam preservados no catálogo.

`serie_semanal.jsonl` preserva os pontos semanais retornados pelo Google Trends e os índices relativos à referência comum. A série mensal continua sendo usada para as métricas sazonais; o gráfico de evolução usa a série semanal, com mais detalhe em períodos como 90 dias.

## Execução na AWS

A Lambda `tnf-<env>-tendencias` coleta os produtos ativos e inativos não deletados pela API do backend, lê email e senha do SSM e grava o mesmo layout no bucket bronze. Ela também grava o resumo da execução e seus eventos em JSONL sob `monitoramento/{execucoes,eventos}/`, para consulta no Athena. O Glue cataloga as tabelas do catálogo, das métricas Trends, das rejeições e do monitoramento; o Athena disponibiliza a visão `vw_tendencias_produtos_atual`.

Na infraestrutura, rode `infra dataset run dev` ou `infra dataset run prod` para iniciar uma coleta, conforme o ambiente. `infra analytics up` configura o Glue e o Athena; não executa uma coleta.

## Produtos inativos e Google Trends

O endpoint do backend lista ativos e inativos não deletados quando o parâmetro `ativos` é omitido. O coletor preserva `produto_ativo` e gera `catalogo.jsonl`; produtos deletados logicamente continuam fora do catálogo. Na massa de demonstração, Cheesecake, Donut e Cupcake são inativos para exercitar a dashboard comercial.

Os produtos são consultados em lotes com referências comuns (`TNF_TRENDS_REFERENCIAS`, padrão `Brigadeiro` e `Brownie`). Se `Cento de <doce>` não tiver dados, o coletor tenta o doce sem o prefixo. Em nomes com vários sabores separados por `/`, vírgula ou `e`, consulta cada sabor e escolhe o de maior interesse relativo médio; `termo_trends` registra o termo selecionado. A série inclui o índice nativo do Trends e `interesse_relativo_referencia`, calculado contra a média geométrica das referências. A métrica relativa permite comparar lotes com mais cuidado; ela não representa buscas absolutas, vendas ou número de pessoas.

## Saídas locais para Grafana

A execução local acumula `arquivos-gerados/monitoramento/execucoes_coleta.csv` e `eventos_coleta.csv`. Na AWS, a Lambda grava o equivalente em JSONL no S3 Bronze. Os registros incluem início/fim, status, ambiente, duração, quantidades de produtos ativos/inativos, nível, etapa e mensagem, sem gravar credenciais.

## Google Trends e limites

O PyTrends usa uma interface não oficial. Os lotes reduzem chamadas; se o Google limitar consultas com erro 429, o coletor tenta novamente com pausas progressivas. Um produto sem dados suficientes é registrado como aviso; falhas na API, produtos duplicados ou estrutura inválida bloqueiam a coleta.

## Testes

```bash
python -m pytest tests
```

Os testes simulam a API e o Google Trends; não fazem chamadas externas.
