# MozStat

Painel de indicadores **ao vivo** de Moçambique. Laboratório de Daniel Marcos (Maputo) — não é um produto de cliente nem um serviço oficial.

**Ao vivo:** https://danielcodemoz.github.io/mozstat/

Os números só aparecem se uma API os devolver. Nada é inventado. Se uma fonte falhar, o cartão mostra erro e um botão para tentar outra vez.

## O que mostra

- População, PIB, esperança de vida, inflação (preços no consumidor, anual) e área de superfície (Banco Mundial)
- Capital (Banco Mundial; dados de país se a API pública responder)
- Línguas, moeda e bandeira se o REST Countries responder. Essa API v3 devolve agora um erro com HTTP 200; o painel trata isso como falha e tenta [apicountries.com](https://www.apicountries.com/alpha/moz)
- Se a fonte ao vivo falhar e este browser já tiver uma leitura anterior, o cartão mostra essa última leitura com a data. Nada é inventado.
- Meteorologia actual em **Maputo, Beira, Nampula e Pemba** (Open-Meteo, sem chave)

## Fontes

- [Banco Mundial / World Development Indicators](https://data.worldbank.org/country/mozambique)
- [REST Countries](https://restcountries.com/)
- [Open-Meteo](https://open-meteo.com/)

Portfólio: [danielpro.dev](https://danielpro.dev)

Código: [github.com/danielcodemoz/mozstat](https://github.com/danielcodemoz/mozstat)
