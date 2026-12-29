# Tabelas dos módulos

O que muda por lei, por lista do governo ou por imposto fica aqui, e não no código dos módulos do [CorrerIA](https://github.com/CorrerIA-Code/CorrerIA).

Cada casa baixa uma cópia por dia e guarda no próprio sistema. Vale a mais nova. Sem internet, vale a que já está lá.

| Tabela | O que tem | Quem usa |
|---|---|---|
| `vaccines.json` | O Calendário Nacional de Vacinação | CronologIA |
| `medicine-icms.json` | O ICMS dos remédios em cada estado | EconomIA |
| `popular-pharmacy.json` | A lista da Farmácia Popular | EconomIA |
| `investment-tax.json` | O imposto de renda dos investimentos | GerencIA |
| `income-tax.json` | O limite da educação no imposto de renda, por ano | GerencIA |
| `ai-prices.json` | O preço do Claude, do Gemini e do ChatGPT | CorrerIA |
| `airports.json` | A cidade de cada aeroporto com voo comercial | CorrerIA |
| `home-limits.json` | A partir de quanto o ar da casa e a terra do vaso pedem atenção | CorrerIA |
| `bank-notices.json` | As palavras dos avisos dos bancos no celular | GerencIA |
| `allergens.json` | Os alimentos das alergias, da Anvisa, com as palavras de cada um | CronologIA e EconomIA |
| `service-addresses.json` | O endereço dos serviços que a pessoa não escolhe | CorrerIA, OdisseIA e o site |
| `google-limits.json` | O que cada serviço do Google dá de graça | CorrerIA, EconomIA, InventarIA e OdisseIA |
| `domestic-worker.json` | O dia em que vence a guia do eSocial | CronologIA |
| `peak-hours.json` | A hora mais cara da luz em cada distribuidora | GerencIA |
| `holidays.json` | As datas dos feriados nacionais, para quando a BrasilAPI não responde | CronologIA, GerencIA e ResolvIA |

Em cada uma, `updated` é o dia em que foi conferida e `source`, a página oficial de onde veio. O módulo recusa uma tabela com a forma errada e fica com a que tinha.

O [robô](../robot/README.md) confere as fontes: os preços das IAs, todo dia; a Farmácia Popular, os aeroportos e os limites do Google, toda quarta. Nas outras, abre um aviso quando algo muda. Se não consegue ler um site por 7 dias, abre um aviso também.
