# Iguassu Inova, turismo e ODS

Estudo de caso com dados públicos.

O que os dados públicos já mostram sobre a relação entre o Festival Iguassu Inova, o turismo em Foz do Iguaçu e os Objetivos de Desenvolvimento Sustentável (ODS), e o que valeria medir nas próximas edições.

- **Estudo interativo:** [brunnovictor.github.io/iguassu-inova-ods](https://brunnovictor.github.io/iguassu-inova-ods/)
- **Resumo em 7 slides:** [PDF](resumo_iguassu_inova.pdf)
- **Apresentação completa:** [7 slides em PDF](apresentacao_iguassu_inova.pdf)

## Principais resultados

- Numa simulação, se de 1% a 10% dos 30 mil inscritos viajaram a Foz por causa do festival, o gasto ficaria entre R$ 0,3 milhão e R$ 6,3 milhões. A conta usa o gasto do turista medido pelo Observatório Nacional de Turismo Sustentável (pelo menos R$ 2.100 por pessoa na viagem) e um cenário com metade disso. Os percentuais são hipóteses.

- De janeiro a outubro de 2026, chegaram 30% mais passageiros de avião a Foz do que no mesmo período de 2025. A conta inclui todos os passageiros, inclusive moradores. Não quer dizer 30% mais turistas.
- O festival de 2026 teve inscritos de todos os estados, mas não encontrei publicado quantas pessoas vieram de cada lugar.
- Saúde, consumo responsável e agricultura somam 47% dos 500 projetos da FIciências 2026, a feira de ciências do festival. Só 6 tratam de turismo ou de um atrativo turístico.

## Proposta

O festival é gratuito e quer democratizar o acesso. Os dados podem mostrar até onde ele chega.

Incluir duas perguntas na inscrição, para quem não mora em Foz:

1. Quantas noites você vai dormir em Foz?
2. Qual é o principal motivo da sua viagem?

E comparar inscritos e presentes, por cidade. Muitas faltas em lugares distantes indicariam que a viagem pode ser uma barreira.

## Dados

Os arquivos estão na pasta [`dados`](dados), em CSV separado por ponto e vírgula.

| Arquivo | Conteúdo | Fonte |
|---|---|---|
| `anac_foz_mensal.csv` | Passageiros e voos por mês, de jan/2023 a out/2026 | ANAC |
| `parque_iguacu_visitantes.csv` | Visitantes do Parque Nacional do Iguaçu em meses selecionados | Governo do Paraná e imprensa |
| `festival_em_numeros.csv` | Números divulgados do festival e da FIciências | Itaipu Parquetec, FIciências e imprensa |
| `ficiencias_2026_ods.csv` | 500 projetos confirmados, com o ODS atribuído neste estudo | FIciências, lista de 19/10/2026 |
| `inscricao_festival_2026_perguntas.csv` | Perguntas do formulário de inscrição | Página arquivada em 28/08/2026 |
| `gasto_turista_set2025.csv` | Faixas de gasto por pessoa na viagem, setembro de 2025 | Itaipu Parquetec, pesquisa de demanda |
| `simulacao_gasto.csv` | Cenários da simulação de gasto | Conta deste estudo |
| `ods_indicadores_turismo.csv` | Situação dos indicadores das metas 8.9 e 12.b | IBGE, ODS Brasil |

Os links de todas as fontes estão no capítulo Método do estudo interativo.

## Como os projetos foram classificados

Cada projeto recebeu um ODS principal, escolhido pelo problema que tenta resolver, não pela técnica que usa. O ODS 4 só vale quando o tema é ensino, e o ODS 9, quando não há outro objetivo claro. Quando o título não permitiu decidir, o projeto ficou como "Sem ODS claro".

## Limites

- A classificação dos projetos por ODS foi feita para este estudo, quase toda pelo título. Não é oficial e pode ter erros.
- Os dados de turismo são mensais e o festival dura quatro dias. Nenhum dado aqui prova que o festival aumentou o turismo.
- O formulário de inscrição consultado é de agosto de 2026 e pode ter mudado até o evento.
- A simulação usa percentuais hipotéticos e o gasto da viagem inteira, que pode incluir passagem e despesas fora de Foz. Não é uma medida do impacto do festival.

## Sobre

Estudo independente de Brunno Victor, graduando em Ciências Econômicas (UNILA), sem vínculo com o Itaipu Parquetec. Dezembro de 2026.

Contato: [LinkedIn](https://www.linkedin.com/in/brunno-victor-75286a13a/)
