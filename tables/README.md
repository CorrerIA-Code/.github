# Tabelas dos módulos

O que muda por lei, por lista do governo ou por imposto fica aqui, e não no código dos módulos do [CorrerIA](https://github.com/CorrerIA-Code/CorrerIA).

Cada casa baixa uma cópia por semana e guarda no próprio sistema. Vale a mais nova. Sem internet, vale a que já está lá.

| Tabela | O que tem | Quem usa |
|---|---|---|
| `vaccines.json` | O Calendário Nacional de Vacinação | CronologIA |
| `medicine-icms.json` | O ICMS dos remédios em cada estado | EconomIA |
| `popular-pharmacy.json` | A lista da Farmácia Popular | EconomIA |
| `investment-tax.json` | O imposto de renda dos investimentos | GerencIA |

Em cada uma, `updated` é o dia em que foi conferida e `source`, a página oficial de onde veio. O módulo recusa uma tabela com a forma errada e fica com a que tinha.

Toda quarta, o [robô](../robot/README.md) confere as páginas oficiais: a Farmácia Popular ele atualiza sozinho; nas outras, abre um aviso quando algo muda.
