# Ponto Digital – Hidros Consultoria

Aplicativo web para registrar a presença dos membros da Hidros Consultoria (UERJ) nos plantões da sede. O membro toca em **Entrada**, **Saída**, **RG** ou **Falta**, confirma os dados na tela de conferência, e o registro vai automaticamente para uma planilha do Google.

O app funciona direto no navegador do celular e pode ser instalado na tela inicial, como um aplicativo.

---

## Como funciona (visão geral)

```mermaid
flowchart LR
  A["Membro abre o app"] --> B["Escolhe o plantão"]
  B --> C{"Ação"}
  C -->|"Entrada, Saída ou RG presencial"| D{"Está na sede?"}
  C -->|"RG online"| K
  D -->|Sim| K["Tela de confirmação"]
  D -->|Não| X["Bloqueado"]
  C -->|"Falta (dia + justificativa)"| K
  K -->|"Confirmar"| E["Registra no aparelho"]
  K -->|"Corrigir"| B
  E --> F["Envia ao Google Apps Script"]
  F --> G[("Planilha: Respostas do Aplicativo")]
  F -.->|"falhou"| H["Fila de pendentes e reenvio automático"]
  H -.-> F
```

| Peça | O que é | Onde fica |
|---|---|---|
| **App** | `index.html` (HTML, Tailwind via CDN e JavaScript puro), mais o manifesto e os ícones para instalação | GitHub Pages |
| **Script** | Google Apps Script publicado como aplicativo da Web, que recebe os registros | Conta Google da Hidros |
| **Planilha** | Google Sheets, aba `Respostas do Aplicativo` | Conta Google da Hidros |

---

## Regras do app

### Identificação
Na primeira vez, o membro **digita o próprio e-mail institucional**. O app não mostra lista de membros nem e-mails de outras pessoas. Só aceita e-mails do domínio definido em `EMAIL_DOMAIN` (`@hidrosconsultoria.com.br`). O e-mail fica salvo só no aparelho dele, e o nome exibido é deduzido do e-mail (ex.: `danilo.braga@...` → "Danilo Braga").

### Plantões
O membro seleciona o bloco do dia. A lista fica na constante `SLOTS` do código. A **RG não aparece mais nessa lista**: ela tem um botão próprio (veja abaixo). O plantão escolhido só vem pré-selecionado se foi escolhido no mesmo dia; num dia novo, o membro precisa escolher de novo.

| Bloco | Horário |
|---|---|
| M3-M4 | 08:50–10:40 |
| M4-M5 | 09:40–11:30 |
| M5-M6 | 10:40–12:30 |
| M6-T1 | 11:30–13:20 |
| T1-T2 | 12:30–14:20 |
| T2-T3 | 13:20–15:10 |
| T3-T4 | 14:20–16:10 |
| T4-T5 | 15:10–17:00 |
| T5-T6 | 16:10–18:00 |

### Botão RG (Reunião Geral)
- O botão **RG** (ícone de reunião de equipe) substituiu o antigo botão "Entrada c/ Atraso".
- Ao tocar no botão, o app pede o **horário da RG de hoje** (início e término, obrigatórios, com término depois do início) e pergunta se a participação é **Presencial** ou **Online**. No mesmo dia, o horário já vem preenchido nas próximas vezes; em outro dia, os campos vêm vazios. Não precisa escolher plantão nem justificativa.
  - **Presencial:** obrigatoriamente exige estar na sede (GPS conferido na hora). Fora da sede, o registro é bloqueado.
  - **Online:** pode ser registrado de qualquer lugar, sem GPS.
- Depois da confirmação, grava na planilha o tipo **Entrada** (coluna G), com o horário e a modalidade na coluna F, por exemplo `RG (18:00 - 20:00 - Online)` ou `RG (18:00 - 20:00 - Presencial)`. É a coluna F que diferencia a RG de uma entrada de plantão. No app, o registro aparece como "Presença RG".
- A RG **não tem horário fixo** (cada reunião pode ser num horário diferente), por isso o membro informa o horário. **Não há controle de atraso** na RG.
- Depois do registro, o botão mostra o selo "Feito ✓" naquele dia.

### Confirmação antes de registrar
Todo registro (Entrada, Entrada c/ Atraso, Saída, Falta e RG) abre primeiro uma **tela de conferência** com plantão e horários, dia, horário do registro, e-mail e justificativa. Nada é gravado nem enviado antes de o membro tocar em **Sim, registrar**. Em **← Corrigir**, o registro é cancelado.

A tela mostra um **aviso em vermelho** quando algo parece errado, por exemplo:
- Entrada em um plantão que ainda está a mais de 30 min de começar ou que já terminou;
- Saída antes do início do plantão ou mais de 1 h depois do fim;
- Saída em plantão diferente da entrada do dia;
- Entrada ou RG repetida no mesmo dia.

Na RG, a tela não faz nenhum aviso de horário, só avisa se a presença já foi registrada no dia.

### Tolerância e atraso
- A tolerância é de **10 minutos** após o início do plantão (`TOLERANCE_MIN`).
- Se o membro tocar em **Entrada** depois disso, o app não registra direto: pede uma **justificativa oficial** e grava como **Entrada c/ Atraso**.
- A **Entrada c/ Atraso** continua existindo, mas não tem mais botão próprio: acontece automaticamente quando a Entrada passa da tolerância.

### Localização (GPS)
- Entrada, Saída (e com isso Entrada c/ Atraso) e RG presencial só funcionam com o membro **dentro de 350 m da sede** (`HQ` e `RADIUS_M`).
- Fora da sede, Entrada e Saída ficam desativadas. **Falta** e **RG online** podem ser registradas de qualquer lugar.
- **Acompanhamento contínuo:** enquanto o app está aberto, o GPS fica ligado e atualiza a posição sozinho. Isso deixa o sinal "aquecido" e mais preciso na hora do registro. O GPS pausa quando o app vai para segundo plano, para economizar bateria.
- **Desconto da imprecisão:** dentro de prédios o celular costuma errar a posição. O app desconta a imprecisão informada pelo próprio celular (até `GPS_ACC_MARGIN_MAX`, 150 m). Exemplo: leitura a 420 m com precisão de ±120 m conta como dentro do raio de 350 m.
- **Várias leituras:** no registro e no botão **GPS ↻**, o app junta leituras por até 15 s (`GPS_SAMPLE_MS`) e fica com a melhor. Usa ao mesmo tempo o GPS e a localização por Wi-Fi/rede, e encerra antes se a leitura já for boa.
- **Reserva por Wi-Fi/rede:** se o modo de alta precisão falhar seguidamente (comum em ambientes fechados), o acompanhamento passa a usar a localização por Wi-Fi/rede.
- **Confirmação recente:** se a presença na sede foi confirmada nos últimos 5 minutos (`GPS_GRACE_MIN`), o registro é aceito mesmo que o sinal oscile no instante do toque.
- A tela mostra a distância e a precisão (±m). As mensagens de erro distinguem permissão negada de sinal fraco.
- **Se um celular ainda falhar na sede:** ativar o Wi-Fi (mesmo sem conectar), ligar a "localização precisa" (Android: Configurações → Localização; iPhone: Ajustes → Privacidade → Serviços de Localização → navegador/app → Localização Exata), chegar perto de uma janela e tocar em **GPS ↻**.
- É preciso permitir a localização no navegador, e o site precisa estar em `https` (o GitHub Pages já está).

### Falta
Ao tocar em **Falta**, o app pergunta primeiro se a falta é em um **Plantão** (usa o plantão escolhido na tela inicial) ou na **RG** (não precisa escolher plantão). Há um único botão de Falta para as duas situações. Na falta da RG, a planilha recebe `RG` na coluna F e **Falta** na coluna G.

Em seguida, o app mostra **5 cartões, de segunda a sexta, com a data de cada dia**, ligados ao calendário real. O membro escolhe o dia da falta (dá para navegar entre as semanas do mês atual; aos sábados e domingos o app mostra a semana seguinte, se ela ainda for do mesmo mês). Dias que já têm Falta ou Entrada registrada no aparelho ficam desativados.

**Somente o mês atual:** a falta só pode ser registrada em dias do mês corrente. Dias do mês anterior aparecem como "Mês anterior" e dias do mês seguinte como "Próximo mês", ambos bloqueados. As setas ‹ e › não navegam para semanas que estão inteiras fora do mês. Exemplo: em dezembro, só dá para marcar falta de 01/12 a 31/12. Se for fim de semana no fim do mês e a semana seguinte já for toda do mês novo, o app mostra a semana atual.

Depois da escolha do dia, o app pede uma **justificativa oficial** (lista de 15 opções, mais um campo livre opcional). O botão **← Trocar dia** permite voltar. Em seguida vem a tela de confirmação. O registro grava o dia escolhido, e a semana e o dia da semana na planilha são calculados a partir dele. Falta pode ser registrada de qualquer lugar.

### Comprovante e histórico
- Cada registro gera um **comprovante** com data, hora, plantão, local e um código (hash) de identificação. Ele abre assim que o ponto é registrado, antes de qualquer outra etapa, e também pode ser aberto de novo pela aba Histórico.
- A aba **Histórico** mostra os registros daquele aparelho, com filtros por texto, tipo e data, e a situação do envio à planilha.
- A aba **Limpeza** está reservada para uma funcionalidade futura.

---

## Envio para a planilha

1. O app monta o registro e envia com `fetch` (método POST) para o endereço do Apps Script.
2. Cada registro tem um **identificador único**. Se o app reenviar o mesmo registro, o script reconhece e **não duplica a linha** (controle de 6 horas).
3. Se a resposta confirmar, o registro fica como **✓ Planilha**. Se não for possível ler a resposta, fica como **Enviado?**. Se falhar, fica **Pendente**.
4. Registros pendentes são reenviados sozinhos ao abrir o app, quando a internet volta e ao tocar em **Reenviar agora** na aba Histórico.
5. O registro **nunca espera** a checagem de conexão: o ponto é salvo no aparelho, o comprovante abre na hora e o envio acontece em segundo plano.
6. O indicador no topo mostra se a planilha está acessível. O app abre já como **Planilha OK** e confirma a conexão em segundo plano, tentando de novo sozinho (a cada 3 segundos, até 8 vezes) se o Google demorar. Só fica vermelho (offline) se a conexão falhar de verdade, e amarelo se a URL não estiver configurada.

### Colunas gravadas na aba `Respostas do Aplicativo`

| Coluna | Conteúdo |
|---|---|
| A | Data e hora |
| B | E-mail |
| C | Nome. **O script não escreve aqui**: use uma fórmula que relacione o e-mail (coluna B) ao nome do membro |
| D | Semana do mês com o intervalo, calculada pelo app. Ex.: `3ª Semana (16/11 a 20/11)`. Vale também para a RG (presencial ou online) |
| E | Dia da semana |
| F | Horário de plantão com os horários. Ex.: `T5-T6 (16:10 - 18:00)`. Na presença da RG grava `RG (18:00 - 20:00 - Online)` (horário informado + modalidade); na falta da RG, só `RG` |
| G | Tipo: Entrada, Entrada c/ Atraso, Saída ou Falta. A presença na RG vai como Entrada e a falta na RG como Falta |
| H | Justificativa de atraso |
| I | Justificativa de falta |
| J | Pontuação. **O script não escreve aqui**: use uma fórmula própria |

O script grava só nas colunas A, B e D a I, na **primeira linha livre** (olhando a coluna B). Por isso as fórmulas das colunas C e J, já preenchidas até o fim da tabela, não atrapalham.

### Como as semanas são contadas
Cada mês é dividido em blocos de segunda a sexta, cortados nos limites do mês. Exemplo, novembro de 2026: 1ª semana 02 a 06, 2ª 09 a 13, 3ª 16 a 20, 4ª 23 a 27 e 5ª apenas 30/11. O app não desconta feriados.

---

## Configuração

### No app (`index.html`)
Tudo fica no bloco `CONFIG` no início do `<script>`:

```js
const CONFIG = {
  WEBHOOK_URL: '...',   // endereço /exec do Apps Script
  TOKEN: '...',         // tem que ser igual ao TOKEN do Código.gs
  HQ: { lat: -22.9122, lng: -43.2358 },
  RADIUS_M: 350,
  TOLERANCE_MIN: 10,
  EMAIL_DOMAIN: 'hidrosconsultoria.com.br', // '' aceita qualquer domínio
  GPS_ACC_MARGIN_MAX: 150, // imprecisão máxima descontada da distância (m)
  GPS_GRACE_MIN: 5,        // presença confirmada vale por X min
  GPS_SAMPLE_MS: 15000     // tempo máximo de busca no registro
};
```

Os plantões (`SLOTS`), o horário da RG (`RG_SLOT`) e as justificativas (`REASONS`) ficam logo abaixo. Não há mais lista de membros no código.

### No Google Apps Script (`Código.gs`)
1. Abra a planilha e vá em **Extensões → Apps Script**.
2. Cole o código do script (`Codigo_v5.gs`) e confira o `TOKEN` e o nome da aba.
3. Clique em **Implantar → Nova implantação → Aplicativo da Web**:
   - **Executar como:** Eu
   - **Quem pode acessar:** Qualquer pessoa
4. Copie o endereço terminado em `/exec` e cole em `WEBHOOK_URL`.

> **Atenção ao alterar o script:** salvar o código **não** publica a mudança. O app usa a versão publicada, e só o botão de testar no editor usa o código salvo. Depois de qualquer mudança, use **Implantar → Gerenciar implantações → editar (lápis) → Nova versão**. Assim a URL continua a mesma e o app não precisa ser atualizado. Criar uma implantação nova gera outra URL, e nesse caso é preciso trocar o `WEBHOOK_URL` no `index.html` e avisar os membros para reabrir o app.

**Conferir a versão publicada:** abra o endereço `/exec` do script no navegador. A resposta traz a versão (por exemplo, `"versao":"v5.1"`). Se a versão não aparecer, a implantação ainda está com o código antigo.

**Manter o script acordado:** o Google "adormece" scripts parados, e a primeira chamada depois disso pode demorar. Para evitar, o script tem a função `manterAcordado`. Crie um acionador (ícone do relógio) com essa função, **Baseado em tempo**, **A cada 5 minutos**, e na primeira vez execute a função e aceite as permissões.

---

## Rotina mensal: trocar de planilha

O endereço do script (`WEBHOOK_URL`) **nunca muda**. O que muda por mês é só a planilha onde o script grava, definida na propriedade `SPREADSHEET_ID`.

**Uma vez só:** no Apps Script, abra **⚙ Configurações do projeto → Propriedades do script** e adicione `SPREADSHEET_ID` com o ID da planilha do mês (o trecho do link entre `/d/` e `/edit`). Depois use **Implantar → Gerenciar implantações → editar → Nova versão**.

**Todo mês:**
1. Faça uma cópia da planilha e apague as linhas antigas só nas colunas A, B e D a I (mantenha as fórmulas de C e J).
2. Copie o ID da planilha nova.
3. Cole o ID na propriedade `SPREADSHEET_ID`. Vale na hora, sem nova versão e sem mexer no app.
4. Execute a função `qualPlanilha` para conferir em qual planilha o app está gravando.

**Cuidados:** mantenha a planilha original, porque o script mora nela. Faça a troca fora do horário de uso. Se o ID estiver errado, os registros ficam como pendentes no aparelho e são reenviados depois que o ID for corrigido.

---

## Publicação e instalação no celular

**Atualizar o app:** edite o `index.html` no GitHub (lápis → colar o código → *Commit changes*). O GitHub Pages publica a nova versão em 1 a 2 minutos, e quem abrir o app já recebe a atualização.

**Arquivos do repositório (todos na raiz, ao lado do `index.html`):**

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app |
| `manifest.webmanifest` | Diz ao navegador que o app é instalável (nome, cores, ícones) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícones do app no Android |
| `apple-touch-icon.png` | Ícone do app no iPhone |

Sem o manifesto e os ícones, o Chrome cria apenas um atalho com a letra "G" em vez de instalar o app. O arquivo principal precisa se chamar exatamente `index.html`.

**Instalar no celular:**
- **Android (Chrome):** abrir o link, esperar alguns segundos, tocar nos três pontinhos e em **Instalar app** (não em "Adicionar à tela inicial", que cria só um atalho).
- **iPhone (Safari):** abrir o link no Safari, tocar em Compartilhar e em *Adicionar à Tela de Início*.

**Se o app instalado parecer antigo:** feche por completo e abra de novo. Se persistir, desinstale, limpe os dados do site em Configurações do Chrome e instale de novo. O histórico local do aparelho é apagado nesse processo, mas o que já foi enviado continua na planilha.

---

## Limitações e cuidados

- **O GPS não é à prova de fraude.** A conferência de local acontece no aparelho do membro e pode ser contornada por quem souber. Ela dificulta o registro à distância, mas não o impede por completo. Também só confere a presença na hora do registro, não entre a Entrada e a Saída. O desconto da imprecisão torna o raio efetivo maior: com o máximo de 150 m, alguém a até cerca de 500 m da sede, com sinal impreciso, pode ser aceito. Para endurecer, reduza `GPS_ACC_MARGIN_MAX`.
- **Segurança do repositório.** O `TOKEN` e o endereço do script ficam visíveis no código. Se o repositório for público, qualquer pessoa pode ver essas informações e tentar enviar registros falsos.
- **Identificação digitada.** O membro digita o próprio e-mail. O app confere só o formato e o domínio, então nada impede alguém de digitar o e-mail de outra pessoa.
- **Planilha não aparece no app.** O app não mostra link da planilha, porque nem todos os membros têm acesso a ela.
- **Histórico por aparelho.** O histórico da aba Histórico fica apenas no celular de quem registrou, separado por endereço do app. Desinstalar o app ou limpar os dados do site apaga esse histórico local. A fonte oficial dos dados é a planilha.
- **iPhone.** O app instalado guarda os dados separados do Safari, então a identificação e a permissão de localização precisam ser feitas de novo dentro do app.

---

## Ideias em estudo (ainda não implementadas)

- **Modo férias:** ativado por uma caixinha na planilha, com plantões ajustados ao período (sem o horário de almoço), uma única Entrada e Saída para dois plantões seguidos, e cálculo de quantos plantões foram cumpridos.
- **Círculo de presença:** indicador percentual de presença de cada membro ao longo das semanas, calculado a partir da planilha.

---

Projeto desenvolvido para a **Hidros Consultoria** (Empresa Júnior da UERJ).
