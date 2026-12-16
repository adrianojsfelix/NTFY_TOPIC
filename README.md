# Alerta de preço do Bitcoin ₿

Página que acompanha o preço do Bitcoin em dólar e avisa toda vez que ele **muda de faixa de US$ 1.000**,
nos dois sentidos: caiu de 42 mil para 41 mil, de 40 mil para 39 mil, ou subiu de 41 mil para 42 mil, e assim por diante.

## Versão para o computador (página no navegador)

- **Windows:** dois cliques em **`bitcoin.bat`** (abre `http://localhost:8766/bitcoin.html`).
- **Mac / Linux:** `./bitcoin.sh`

Clique em **Testar alerta** uma vez: o navegador pede permissão para mostrar notificações e libera o som.
Depois é só deixar a aba aberta (pode ficar minimizada ou em segundo plano).

## Como avisa

- Som (três bipes subindo ou descendo), faixa colorida na página e o título da aba piscando.
- Notificação do sistema (aparece mesmo com o navegador minimizado).
- Voz em português, se ligar a opção.
- **No celular (opcional):** instale o app gratuito **ntfy** (Android/iPhone), inscreva-se num tópico com um nome difícil de adivinhar
  e coloque o mesmo nome no campo "ntfy.sh" da página. Os alertas chegam como notificação no celular.
  Atenção: quem souber o nome do tópico também vê as mensagens.

## Ajustes

| Ajuste | Para que serve |
|---|---|
| Avisar a cada (US$) | Tamanho da faixa. 1000 = avisa a cada mil dólares. Pode usar 500, 2000 etc. |
| Margem contra "pisca-pisca" | Quando o preço fica oscilando em cima de 42.000, ele só avisa depois de passar a fronteira por essa folga (padrão US$ 50). |
| Checar a cada (segundos) | De quanto em quanto tempo busca o preço (padrão 15 s). |

O preço vem da Coinbase; se ela não responder, tenta Kraken, CoinGecko e Binance.
O histórico de alertas fica salvo no navegador.

**Limitações:** só funciona com o computador ligado e a aba aberta. Com a aba em segundo plano por muito tempo,
o Chrome pode reduzir a checagem para uma vez por minuto.

## Versão para o celular (sem computador ligado) 📱

Esta versão roda sozinha nos servidores do GitHub, a cada 5 minutos, e manda o alerta direto para o celular pelo app **ntfy**.
É grátis, porque o repositório é público.

### Configurar (uma vez só)

1. **No celular:** instale o app **ntfy** (Play Store ou App Store), toque em **+** e inscreva-se num tópico com um nome
   difícil de adivinhar, por exemplo `btc-alerta-7f3k9q2m`. Quem souber esse nome também recebe os alertas, por isso não use algo óbvio.
2. **No GitHub:** abra o repositório → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
   - Name: `NTFY_TOPIC`
   - Secret: o mesmo nome de tópico do passo 1.
3. **Testar:** aba **Actions** → **Alerta Bitcoin** → **Run workflow** (com "Só mandar uma notificação de teste" marcado).
   Em menos de um minuto chega "Teste do alerta de Bitcoin" no celular.

Pronto. Na primeira checagem automática chega "Monitor do Bitcoin ligado" com o preço e as próximas fronteiras.
Depois disso, só chega notificação quando o preço muda de faixa.

### Ajustes (opcional)

Em **Settings → Secrets and variables → Actions → aba Variables** dá para criar:

| Variável | Padrão | Para que serve |
|---|---|---|
| `BTC_STEP` | `1000` | Tamanho da faixa em dólares. |
| `BTC_BUFFER` | `50` | Folga para não apitar quando o preço fica oscilando na fronteira. |

### Bom saber

- O GitHub não garante o horário exato: às vezes a checagem atrasa alguns minutos. Cada execução fica checando a cada 30 segundos por 4 minutos.
- A faixa atual fica guardada no branch `btc-estado`. Ele só é atualizado quando a faixa muda.
- O agendamento só funciona no branch principal do repositório.
- Se o repositório ficar 60 dias sem nenhuma atividade, o GitHub pausa o agendamento e manda um e-mail. Para religar, é só clicar em **Enable workflow** na aba Actions.

Arquivos: `btc_alerta.py` (o verificador) e `.github/workflows/btc-alerta.yml` (o agendamento).
