# Monitor do Gestão de Acordos

Confere a cada 5 minutos se https://gestaodeacordos.bookplay.com.br está no ar
(site e login) e avisa no WhatsApp quando cai e quando volta. Roda no GitHub,
fora da empresa: se a internet ou o servidor da empresa cair, o aviso chega
mesmo assim.

**Por que um repositório separado:** o gestão vai ficar privado, e em
repositório privado um monitor de 5 em 5 minutos gastaria ~8.600 min/mês de
Actions (o crédito gratuito é ~2.000). Em repositório **público** o Actions é
gratuito. Aqui não há código do gestão, só este monitor; os números de
WhatsApp ficam em segredo do repositório, que não aparece para ninguém.

## Como ligar (uma vez)

1. **Cada pessoa que vai receber o aviso ativa o CallMeBot no próprio WhatsApp:**
   adicione o contato do CallMeBot e mande a mensagem de ativação, conforme as
   instruções em https://www.callmebot.com/blog/free-api-whatsapp-messages/ .
   Ele responde com uma **chave** (apikey).
2. Crie no GitHub um repositório **público** chamado `monitor-gestao`, vazio.
3. Envie esta pasta para ele:
   ```
   git remote add origin https://github.com/<sua conta>/monitor-gestao.git
   git push -u origin main
   ```
4. No repositório: Settings › Secrets and variables › Actions › **New repository secret**:
   - `MONITOR_WHATSAPP`: uma linha por pessoa, no formato
     `+5514999999999 CHAVE_DO_CALLMEBOT`
   - `MONITOR_SUPABASE_PUBLISHABLE_KEY` (opcional): a chave publicável do
     Supabase (a mesma `VITE_SUPABASE_ANON_KEY` do site, que já é pública no
     navegador). Com ela o monitor testa o login de verdade; sem ela, só
     confere que o caminho até o Supabase responde.
5. Actions › «Monitor do site» › **Run workflow** com «Mandar uma mensagem de
   teste» marcado. A mensagem de teste tem de chegar em todos os números.

## Como funciona

- Três tentativas com 20 s entre elas antes de avisar, para um soluço não
  virar alarme.
- Um aviso quando cai e um quando volta (não repete a cada 5 minutos).
- O agendamento do GitHub pode atrasar alguns minutos em horário de pico.
- `manter-vivo.yml` faz um commit no dia 1 de cada mês: o GitHub desliga
  agendamentos de repositório público parado há 60 dias.
