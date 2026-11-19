---
nalata_id: maua_sp
nalata_label: Mauá — SP
nalata_latasAlvoM12: 180
nalata_precoMinimo: 100
nalata_precoMaximo: 140
nalata_qtdObras: ~910 reformas/ano (estimativa)
nalata_qtdEdif: ~480 torres residenciais (estimativa)
nalata_qtdCond: ~400 condomínios verticais (estimativa)
nalata_qtdConst: ~45 construtoras/empreiteiras relevantes (hipótese)
nalata_qtdCltes: ~240 clientes comerciais abordáveis (estimativa)
nalata_score: 6.8
nalata_taxaConversao: 5
---

# NaLata Descarte Inteligente — Simulação territorial: Mauá/SP
**Data de referência:** 19/11/2026 · **Território:** município de Mauá/SP exclusivamente, sem incluir Santo André, Ribeirão Pires ou São Caetano do Sul.  
**Status:** PRÉ-VIABILIDADE CONDICIONADA, não aprovada para implantação incondicional.  
**Metodologia:** Roteiro territorial NaLata v2.0 (equação urbana) + parâmetros do Dashboard REV8 atualmente implementado em `src/lib/nalata-model.ts`.

> **Revisão da pré-análise de 20/10/2026:** a faixa então mencionada de 230–330 locações/coletas mensais no M12 era triagem inicial, sem lastro documental suficiente. Após verificar o estoque de apartamentos do Censo 2022, adota-se **180 ciclos/mês no M12 moderado, como hipótese conservadora a validar**. Não considerar 230–330 como estimativa financeira validada, nem declarar cumprido o corte comercial de 200 ciclos/mês.

## 1. Contexto do território
Mauá integra o Grande ABC, possui elevada densidade demográfica e uma malha urbana predominantemente residencial horizontal. A NaLata pode atender obras de pequeno e médio porte em apartamentos, condomínios, comércios e manutenção predial onde o uso de caçambas é difícil. A população numerosa não deve ser confundida com estoque equivalente de condomínios verticais: este é o principal limitador da tese comercial.

A cobertura inicial deve ser restrita a bolsões de verticalização e polos de reforma; a hipótese de expansão para municípios vizinhos não integra este estudo e exige análise territorial própria.

## 2. Dados oficiais e observáveis
| Indicador | Valor | Natureza / referência |
|---|---:|---|
| População residente | 418.261 | IBGE, Censo 2022 |
| Densidade demográfica | 6.753,01 hab./km² | IBGE, Censo 2022 |
| Área territorial | 62,034 km² | IBGE, referência 2025; não usar para recalcular a densidade de 2022 |
| Domicílios particulares permanentes ocupados | ~152,6 mil | Censo 2022, compilação baseada em SIDRA; pequenas variações decorrem da definição/extração |
| Apartamentos ocupados | ~18.247 | Compilação de dados do IBGE/SIDRA 9935 (ver fontes); requer conferência na tabela original antes de divulgação a investidor |
| Participação de apartamentos entre os ocupados | ~12,0% | 18.247 ÷ 152.582; cálculo aproximado |
| Casas e demais tipologias | ~88,0% | Complemento aproximado, não cadastro edilício |

**Limitação relevante:** o dado de 18.247 refere-se a apartamentos **ocupados**, não a todo estoque, que pode incluir imóveis vagos/ocasionais. Não se encontrou série municipal conferida de apartamentos totais, torres residenciais e condomínios; os quantitativos abaixo são estimativas conservadoras sobre o universo ocupado, sujeitas a revisão.

## 3. Leitura estratégica
**Forças:** mais de 418 mil moradores, área compacta, presença de edifícios e atividade imobiliária no Grande ABC, serviços e profissionais que atendem reformas. A densidade facilita prospecção e roteirização em microáreas.

**Riscos:** somente cerca de 12% dos domicílios ocupados são apartamentos; mercado de reformas em casas pode ter demanda e preço distintos do serviço em edifícios; destinação comercial licenciada não foi contratada ou validada; sensibilidade a preço e custo de transporte; não há cadastro auditado dos condomínios verticais atendíveis.

**Microáreas para diligência em campo (não representam contagem de torres confirmada):** Centro/Vila Noêmia, Jardim Pedroso, Vila Bocaina e corredores com conjuntos residenciais. Verificar concentração real em mapa de empreendimentos, síndicos e administradoras antes de fixar rotas ou prometer cobertura.

## 4. Mercado imobiliário — SECOVI-SP, construção civil e reformas
Estudo Brain/Secovi-SP para o Grande ABC, **janeiro–junho de 2025**, registrou em Mauá:
- **364 unidades residenciais lançadas**;
- **221 unidades residenciais vendidas**;
- **544 unidades na oferta final de junho de 2025**.

Esses são fluxos e estoque comercial de **imóveis novos**; não são equivalentes a obras de reforma, condomínios ou clientes contratantes. Há publicações posteriores do Secovi-SP; os valores acima são deliberadamente identificados pelo período exato, sem extrapolação para 2026. Não se verificou contagem municipal atual de alvarás de reformas, nem cadastro das construtoras realmente ativas no ICP NaLata.

## 5. Dados do território mapeado — cenário de trabalho
| Campo do simulador | Premissa moderada | Natureza |
|---|---:|---|
| Apartamentos ocupados, universo de referência | 18.247 | Censo 2022 compilado |
| Média de apartamentos por torre | 38 | Hipótese de região metropolitana |
| Torres residenciais equivalentes | ~480 | Estimativa matemática |
| Média de torres por condomínio | 1,20 | Hipótese de composição |
| Condomínios verticais | ~400 | Estimativa matemática |
| Taxa anual de reforma de apartamentos | 5,0% | Hipótese moderada NaLata v2.0 |
| Obras/reformas potenciais por ano | ~910 | Estimativa matemática; apenas apartamentos |
| Construtoras e empreiteiras aderentes | ~45 | Hipótese, faixa 30–60 |
| Clientes comerciais potencialmente abordáveis | ~240 | Estimativa deduplicável, não contratos |
| Meta de ciclos/locações atendidas no M12 | **180/mês** | Hipótese operacional condicionada |
| Score NaLata™ | **6,8/10** | Nota interna preliminar |
| Conversão territorial para prospecção | 5% | Hipótese metodológica, não taxa histórica |
| Preço B2B / B2C por ciclo | R$ 100 / R$ 140 | Faixa indicativa **não validada** com clientes |

**Não confundir:** 180 ciclos/locações por mês **não são 180 clientes nem necessariamente 180 tambores físicos**. A necessidade de estoque varia com os ciclos por lata/mês. A meta ainda não foi validada por funil comercial ou capacidade operacional.

## 6. Justificativa técnica dos números (equação urbana obrigatória)
A equação do roteiro v2.0 foi aplicada ao estoque de apartamentos **ocupados** identificado:

```text
apartamentos_ocupados_referencia = 18.247
media_unidades_por_torre = 38
torres_equivalentes = 18.247 / 38 = 480,18 ≈ 480

media_torres_por_condominio = 1,20
condominios_estimados = 480 / 1,20 = 400

taxa_anual_de_reforma = 5,0%
obras_reformas_apt_ano = 18.247 * 0,05 = 912,35 ≈ 910
```

Coerência reversa: 480 torres × 38 apartamentos ≈ 18.240 apartamentos; 400 condomínios × 1,2 torre ≈ 480 torres.

**ICP comercial (~240, não contratos):** ~140 condomínios priorizados (35% dos 400), ~15 administradoras, ~45 construtoras/empreiteiras/manutenção e ~40 arquitetos/engenheiros/especificadores. A soma é uma lista-alvo **hipotética**, sujeita a levantamento e deduplicação. Administradoras podem ter edifícios em comum; nenhum número constitui cadastro comprovado.

**Limite de demanda:** 910 reformas/ano não significam 910 contratos NaLata; nem cada reforma exige o mesmo número de ciclos. A meta M12 = 180 ciclos/mês implica 2.160 ciclos anuais quando anualizada, podendo abranger ciclos múltiplos por obra, contratos recorrentes e obras não residenciais, mas **não foi demonstrada** a carteira necessária para essa conversão. Por isso a antiga faixa de 230–330 não foi mantida no cenário moderado.

## 7. Perfil operacional recomendado
- Implantação com kit inicial de 60 tambores de 200 L e veículo leve; expandir somente após comprovar utilização e margem por ciclo.
- Parametrização ilustrativa do REV8: **1 ciclo por lata física/mês** → meta M12 de 180 ciclos requer até **180 tambores físicos**; se comprovados **2 ciclos por lata física/mês**, a mesma demanda exigiria aproximadamente 90 tambores, com giro real demonstrado.
- Capacidade referencial EFFA V21: até 20 tambores vazios e **6 cheios por viagem**. Atender 180 coletas/mês demanda pelo menos 30 viagens com carga cheia na capacidade de referência (sem contar deslocamentos sem carga/entregas); o plano de rotas, peso legal e equipe precisam ser dimensionados.
- O cliente pode encher os tambores ou contratar equipe NaLata para fazê-lo, com preço adicional e segurança operacional.
- Começar por condomínios/administradoras e escritórios de arquitetura, testando o segmento de reformas residenciais horizontais **separadamente**, pois sua economia pode diferir.

## 8. Infraestrutura e conformidade RCC — GATE CRÍTICO
A Prefeitura de Mauá informa **5 ecopontos**, uso destinado a munícipes e aceite de entulho em **pequenas quantidades (até cinco sacos)**, com comprovação de residência conforme a situação da placa do veículo. **Esses ecopontos não podem ser tratados como destino comercial autorizado para o serviço NaLata.**

Existe referência municipal à destinação dos pequenos volumes coletados a ATT no plano de saneamento, mas **não foram confirmados**: operador comercial receptor, licença vigente, endereço apropriado, preço por tonelada/m³, classes de RCC admitidas, aceitação de carga empresarial, exigências de SIGOR-RCC/CTR/MTR ou horários. A operação depende de parecer regulatório e contrato de destino licenciado antes da primeira coleta.

Aplicar classificação CONAMA 307 e regras estaduais/municipais pertinentes; validar cadastro do transportador, documentação e rastreabilidade de cada carga. Não considerar destinação comercial resolvida pelo simples fato de existir ecoponto municipal.

## 9. Classificação de viabilidade
**Score preliminar: 6,8/10 — OPERAÇÃO ADAPTADA, diligência necessária.**

| Critério | Peso | Nota | Leitura |
|---|---:|---:|---|
| População | 10% | 8,0 | Porte acima do corte de 300 mil habitantes |
| Densidade | 10% | 9,5 | Município compacto |
| Apartamentos / verticalização | 20% | 6,0 | Participação de apartamentos reduzida |
| Condomínios | 15% | 6,0 | Quantidade ainda estimada |
| RCC licenciado | 15% | 5,0 | Receptor comercial não validado |
| Mercado imobiliário | 15% | 7,5 | Lançamentos documentados em 2025 |
| Logística | 10% | 7,0 | Potencial de rotas, sem teste operacional |
| Renda / ticket | 5% | 7,0 | Precificação ainda não pesquisada |

Média ponderada = **6,775 ≈ 6,8**. A nota é julgamento de pré-viabilidade, não indicador estatístico, certificação, promessa de resultado ou autorização para investir.

**Revisão de prioridade:** a prioridade alta atribuída em triagem de 20/10/2026 fica **condicionada**, pois o universo vertical sustentado pelos dados obtidos é mais limitado do que se inferia inicialmente. Não considerar atingido o corte comercial de 200 ciclos/mês no cenário moderado: a meta de trabalho é 180, ainda não validada.

## 10. Estratégia recomendada
1. Georreferenciar 100 a 150 condomínios verticais e validar torres/apartamentos por microárea; conferir especialmente o estoque de imóveis vagos e não ocupados.
2. Entrevistar pelo menos 20 administradoras/síndicos e 15 arquitetos/empreiteiros; registrar demanda por ciclo, frequência e preço viável.
3. Cotar no mínimo dois destinos comerciais licenciados (quando disponíveis) e mapear prazo, rota, custo, documentação e classe de RCC.
4. Medir ocupação, giro de tambores, custo por coleta, dias de ciclo e custo comercial com piloto controlado de 60 latas.
5. Reavaliar a meta para **200+ ciclos mensais** somente mediante evidências de demanda, capacidade e margens. A hipótese antiga de 230–330 somente pode retornar após esses testes.

## 11. Premissas para simulação financeira — Dashboard REV8
A versão do código consultada em 19/11/2026 é a **REV8**, cujo driver central é a quantidade de ciclos/locações atendidos × preço médio por ciclo. **Não aplicar a fórmula REV6 do glossário antigo à receita atual da aplicação.**

| Parâmetro | Valor de entrada ilustrativo |
|---|---:|
| Modo | 1 colaborador |
| Cenário | Moderado |
| Meta M12 | 180 ciclos/locações no mês |
| Latas iniciais | 60 físicas |
| Ciclos por lata/mês | 1 (hipótese conservadora) |
| Preço mínimo B2B / ciclo | R$ 100 |
| Preço máximo B2C / ciclo | R$ 140 |
| Mix de avulsas (default UI, a validar) | 82% |
| Preço ponderado implícito | R$ 132,80 / ciclo |
| Leads/semana, conversão de leads | 20; 30% (defaults UI, não dados locais) |
| `nalata_taxaConversao` territorial | 5% (indicador de prospecção, distinto de conversão de leads da UI) |
| Custos fixos, viagens, giro, capital de giro | Recalcular no motor REV8 com cotações locais |

**Receita bruta ilustrativa no M12, mantendo 1 ciclo/lata/mês e R$ 132,80 por ciclo:**

| Cenário REV8 | Fator de meta M12 do código | Ciclos M12 | Receita M12 indicativa |
|---|---:|---:|---:|
| Conservador | 0,90 | 162 | R$ 21.513,60 |
| Moderado | 1,00 | 180 | R$ 23.904,00 |
| Otimista | 1,20 | 216 | R$ 28.684,80 |

Os fatores acima são os atualmente configurados na função `FATORES_CENARIO` do REV8. A aplicação calcula a rampa real com seus parâmetros; os números mostrados são **apenas uma sensibilidade aritmética da receita de M12**, sem impostos, frete, descarte, pessoal, reposição de latas e capital de giro. **Não representam lucro, DRE validada nem payback aprovado.** Os preços B2B/B2C e o mix deverão ser substituídos por dados locais.

## 12. Nota metodológica e limitações
Os dados de população, densidade e área são oficiais, com seus anos explícitos. Apartamentos ocupados e domicílios foram obtidos de compilação pública baseada no Censo/IBGE e devem ser conferidos no SIDRA original antes de material externo. Edifícios, condomínios, empresas, clientes e reformas são estimativas técnicas moderadas baseadas em equação urbana — **não contagens físicas nem leads concretos**. O volume anual estimado cobre reformas de apartamentos e não pretende representar todas as obras do município. A renda e o custo de destinação não tiveram confirmação local suficiente nesta rodada.

A modelagem não garante retorno de franquia. O investimento base, taxa de franquia, royalties, financiamento, salários, tributação e custos variáveis precisam ser reconciliados com a COF/contratos e preços vigentes antes de circular DRE de venda. A fronteira territorial se limita a Mauá.

## 13. Gates obrigatórios para decisão
- **G1 Ambiental:** licença de transportador e receptor, classificação de RCC, CTR/MTR/SIGOR conforme aplicabilidade, cotação e rastreabilidade formal.
- **G2 Imobiliário:** estoque total de apartamentos, localização de torres, condomínios e construtoras verificados.
- **G3 Comercial:** 20+ entrevistas, taxa e ticket aferidos, funil de clientes suficientes para M12 moderado.
- **G4 Operacional:** piloto de capacidade e custos da EFFA V21, rotas, equipe, permanência de lata e ciclos/mês.
- **G5 Financeiro:** DRE REV8 por modo e cenário com dados reais, capital de giro e retorno de caixa; confirmar ou rejeitar o corte de 200 ciclos/mês.

**Parecer:** cadastrar o território para simulações **preliminares**, mas não declarar a franquia de Mauá aprovada ou pronta para venda sem concluir os gates.

## 14. Fontes utilizadas
1. IBGE — Cidades e Estados: Mauá/SP (população Censo 2022, densidade 2022, área 2025): https://www.ibge.gov.br/cidades-e-estados/sp/maua.html
2. IBGE — Censo 2022 / tabelas de características dos domicílios: https://www.ibge.gov.br/estatisticas/sociais/populacao/2098-np-censo-demografico/22827-censo-demografico-2022.html?edicao=39224
3. Compilação IBGE/SIDRA 9935 e 4714 para apartamentos ocupados e domicílios (18.247 e 152.582): https://raislife.com/apartamentos/maua/
4. Brain / Secovi-SP, Pesquisa Grande ABC, 2º trimestre de 2025 (lançamentos, vendas, oferta): https://secovi.com.br/wp-content/uploads/2025/09/estudo-mercado-imobiliario-abc-2025-2t.pdf
5. Secovi-SP — séries e pesquisas do Grande ABC, períodos adicionais: https://secovi.com.br/pesquisas-e-indices/
6. Prefeitura de Mauá, Secretaria de Serviços Urbanos (ecopontos, limite de cinco sacos, público-alvo): https://www.maua.sp.gov.br/Secretarias/Detalhes/32
7. Roteiro NaLata v2.0 no repositório: `nalata_roteiro_simulacao_financeira_base_v2.md`.
8. Código do simulador financeiro corrente no repositório: `src/lib/nalata-model.ts` — REV8, lido em 19/11/2026.

---
**Uso:** análise interna de expansão e parametrização do Dashboard NaLata. Revisar após validação das fontes primárias e gates.
