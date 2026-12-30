# <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/sheet.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;Tabelas dos módulos

O que muda por lei, por lista do governo ou por imposto fica aqui, e não no código dos módulos do [CorrerIA](https://github.com/CorrerIA-Code/CorrerIA).

Cada casa baixa uma cópia por dia e guarda no próprio sistema. Vale a mais nova. Sem internet, vale a que já está lá.

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/sparkles.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;IA

| Tabela | O que tem | Quem usa |
|---|---|---|
| `ai-prices.json` | O preço do Claude, do Gemini e do ChatGPT | CorrerIA |
| `ai-models.json` | O dia em que cada modelo do Claude, do Gemini e do ChatGPT sai do ar, e quem entra no lugar | CorrerIA e EconomIA |
| `starting-models.json` | O modelo de uma chave nova e o melhor custo-benefício | CorrerIA |
| `openrouter-limits.json` | Os limites grátis do OpenRouter e o nome do modelo automático | CorrerIA |
| `ai-errors.json` | As palavras com que se reconhece por que uma IA recusou o pedido | Os oito módulos |
| `speech-privacy.json` | Para onde vai o áudio do Falar | Os oito módulos |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/shopping-cart.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Compras e lojas

| Tabela | O que tem | Quem usa |
|---|---|---|
| `stores.json` | As lojas da internet, os clubes com frete grátis, os endereços que não são loja, os atacadistas, as bandeiras de posto e os laboratórios com dois nomes | EconomIA |
| `flyer-sites.json` | Os sites que juntam folhetos de mercado: o endereço, a página de cada loja e as imagens | EconomIA |
| `robot-walls.json` | Os sinais de que um site barrou o programa | CorrerIA e EconomIA |
| `popular-pharmacy.json` | A lista da Farmácia Popular | EconomIA |
| `medicine-icms.json` | O ICMS dos remédios em cada estado | EconomIA |
| `receipt-portals.json` | Onde cada estado mostra a nota do consumidor pela chave | CorrerIA e InventarIA |
| `payment-codes.json` | As formas de pagamento e as bandeiras de cartão da nota fiscal | CorrerIA e InventarIA |
| `product-codes.json` | Os códigos fiscais que dizem se um produto da nota é de pets, limpeza, casa e outros tipos, com o nome oficial de cada um | InventarIA |
| `suggested-names.json` | Os nomes de milhas, níveis de conta e clubes de loja | EconomIA e GerencIA |
| `parcel-phrases.json` | As frases com que as lojas falam de uma encomenda por e-mail: comprada, a caminho, saiu para entrega, entregue | CorrerIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/wallet.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Dinheiro

| Tabela | O que tem | Quem usa |
|---|---|---|
| `banks.json` | Os bancos mais comuns e a página de ofertas de cada um | GerencIA |
| `bank-notices.json` | As palavras dos avisos dos bancos no celular | GerencIA |
| `mail-servers.json` | O servidor de cada provedor de e-mail e qual senha ele aceita, para ler as faturas | GerencIA |
| `subscriptions.json` | As assinaturas e a página de preços de cada uma | GerencIA |
| `investment-tax.json` | O imposto de renda dos investimentos | GerencIA |
| `income-tax.json` | O limite da educação no imposto de renda, por ano | GerencIA |
| `starting-rates.json` | O CDI, a Selic, o IPCA e a TR de partida | GerencIA |
| `savings-rule.json` | A regra da poupança, para quando falta o número do Banco Central | GerencIA |
| `card-iof.json` | O IOF da compra no exterior, com o dia de cada mudança | GerencIA |
| `health-plan.json` | O prazo de reembolso do plano de saúde, da ANS | GerencIA |
| `domestic-worker.json` | O dia em que vence a guia do eSocial | CronologIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/house.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Casa e aparelhos

| Tabela | O que tem | Quem usa |
|---|---|---|
| `home-limits.json` | A partir de quanto o ar da casa e a terra do vaso pedem atenção | CorrerIA |
| `appliance-states.json` | O que cada palavra do estado de uma lavadora, secadora, lava-louças ou forno quer dizer: trabalhando, terminou, parado | CronologIA |
| `peak-hours.json` | A hora mais cara da luz em cada distribuidora | GerencIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/stethoscope.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Saúde

| Tabela | O que tem | Quem usa |
|---|---|---|
| `vaccines.json` | O Calendário Nacional de Vacinação | CronologIA |
| `allergens.json` | Os alimentos das alergias, da Anvisa, com as palavras de cada um | CronologIA e EconomIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/calendar-days.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Agenda e tempo

| Tabela | O que tem | Quem usa |
|---|---|---|
| `holidays.json` | As datas dos feriados nacionais, para quando a BrasilAPI não responde | CronologIA, GerencIA e ResolvIA |
| `calendar-services.json` | Os calendários do Home Assistant e os serviços de chamada de vídeo que o CronologIA reconhece | CronologIA |
| `weather-regions.json` | As regiões que o INMET escreve nos avisos de tempestade, por estado | CronologIA |
| `weather-codes.json` | O tempo de cada código do WeatherAPI.com, lido da lista deles | Site |
| `disaster-names.json` | Os nomes dos desastres dos alertas da Defesa Civil, em português | CronologIA |
| `windows-zones.json` | O nome que o Windows e o Outlook dão a cada fuso, lido do Unicode CLDR | Site |
| `airports.json` | A cidade de cada aeroporto com voo comercial | CorrerIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/clapperboard.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Filmes, jogos e fotos

| Tabela | O que tem | Quem usa |
|---|---|---|
| `streamings.json` | Os streamings do Brasil, para quem não tem a chave do TMDB | OdisseIA |
| `giveaway-stores.json` | As lojas que podem ser escolhidas nos Jogos grátis | OdisseIA |
| `store-codes.json` | Os códigos dos programas das lojas de jogos | OdisseIA |
| `age-ratings.json` | As faixas da classificação indicativa | OdisseIA |
| `video-sites.json` | Os sites de vídeo e as redes sociais, onde a receita não vem escrita | MemorIA |
| `google-photos.json` | Os dois códigos com que se lê um álbum compartilhado do Google Fotos | CorrerIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/scale.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Leis e segurança

| Tabela | O que tem | Quem usa |
|---|---|---|
| `consumer-law.json` | Os prazos do Código do Consumidor | InventarIA e ResolvIA |
| `scam-signs.json` | Os sites oficiais das marcas que os golpes mais imitam, e os encurtadores de link | CorrerIA |
| `known-networks.json` | As redes do Claude e da Cloudflare, para o Avisar acesso estranho | CorrerIA |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/globe.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Serviços de fora

| Tabela | O que tem | Quem usa |
|---|---|---|
| `service-addresses.json` | O endereço dos serviços que a pessoa não escolhe | CorrerIA, EconomIA, GerencIA, InventarIA, OdisseIA e o site |
| `api-versions.json` | A versão da API de cada serviço de fora | Todos, menos o MemorIA, e o site |
| `service-limits.json` | O tamanho que o WhatsApp, o Telegram, a Alexa, o Gemini Notebook, o ChatGPT, o Gemini, o Brave, o Xbox e um sensor do Home Assistant aceitam | CorrerIA, EconomIA, InventarIA, MemorIA e OdisseIA |
| `service-errors.json` | Os códigos de erro do WhatsApp, da Microsoft, do Google, da Shopee e do AliExpress que pedem um passo | CorrerIA e EconomIA |
| `google-limits.json` | O que o Google, o TomTom e a OMDb dão de graça, e quantos lugares, paradas e lojas cabem num pedido | CorrerIA, EconomIA, InventarIA e OdisseIA |
| `whatsapp-price.json` | Quantas respostas o WhatsApp dá de graça e quanto custa cada uma depois | CorrerIA |
| `amazon-app.json` | O código e as versões do aplicativo da Amazon, para a Alexa e o Kindle | CorrerIA e OdisseIA |
| `browser.json` | A versão do Chrome de hoje, para as páginas que recusam navegador velho | CorrerIA, EconomIA e GerencIA |
| `push-services.json` | Quem entrega o aviso de cada navegador | O site |
| `phone-codes.json` | O código de telefone de cada país e os DDDs do Brasil, do libphonenumber, do Google | MemorIA, ResolvIA e o site |

## <img src="https://raw.githubusercontent.com/CorrerIA-Code/CorrerIA/main/apps/correria/docs/icons/repeat.svg" width="24" height="24" align="absmiddle" alt="">&nbsp;Como cada uma fica em dia

Em cada uma, `updated` é o dia em que foi conferida e `source`, a página oficial de onde veio. O módulo recusa uma tabela com a forma errada e fica com a que tinha.

O [robô](../robot/README.md) confere as fontes: os preços e o fim dos modelos das IAs, todo dia; a Farmácia Popular, os aeroportos, os limites do Google, os sites oficiais e os códigos dos aplicativos, toda quarta. Também diz quando aparece um streaming, uma loja ou um modelo de IA que ainda não está aqui. Nas outras, abre um aviso quando algo muda. Se não consegue ler um site por 7 dias, ou se o site passa a recusar robôs, abre um aviso também.
