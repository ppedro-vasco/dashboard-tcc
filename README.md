# Dashboard do TCC: percepção de fake news em mídias sociais

Dashboard estático com os resultados da pesquisa do meu Trabalho de Conclusão de Curso sobre a credibilidade de conteúdos em mídias sociais.

**Ver online:** <https://ppedro-vasco.github.io/dashboard-tcc/>

## O que ele mostra
- Total de respostas e de entrevistados.
- Taxa de acerto geral: conteúdo falso avaliado com 1 ou 2, ou verdadeiro avaliado com 4 ou 5, numa escala de 1 a 5.
- Plataforma percebida como menos confiável.
- Gráfico de média de credibilidade por plataforma percebida.
- Gráfico de taxa de acerto por faixa etária.

## Dados
`dashboard_data.json` tem 972 respostas de 70 entrevistados sobre 10 conteúdos, reunidas de três formulários (um em PHP com MySQL e dois no Google Forms). Cada registro é uma resposta, com perfil sem nome (faixa etária, escolaridade, ocupação), o conteúdo avaliado, a nota dada e as plataformas real e percebida.

## Tecnologias
HTML, CSS e JavaScript puro, com [Chart.js](https://www.chartjs.org/). Sem etapa de build.

## Como rodar localmente
A página carrega o JSON com `fetch`, então precisa de um servidor local (abrir o arquivo direto não funciona):

```bash
git clone https://github.com/ppedro-vasco/dashboard-tcc.git
cd dashboard-tcc
python -m http.server 8000
```

Depois acesse <http://localhost:8000>.
