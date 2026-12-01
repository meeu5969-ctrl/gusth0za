const { default: makeWASocket, useMultiFileAuthState } = require('@whiskeysockets/baileys')
const P = require('pino')

const NUMERO_BOT = '5593991602743'
const NUMERO_VOCE = '5592981318812@s.whatsapp.net'

async function start() {
  const { state, saveCreds } = await useMultiFileAuthState('sessao')
  const sock = makeWASocket({
    auth: state,
    logger: P({ level: 'silent' }),
    printQRInTerminal: false,
    browser: ['Bot', 'Chrome', '1.0']
  })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', async (u) => {
    if (u.connection === 'open') {
      console.log('BOT CONECTADO!')
      await sock.sendMessage(NUMERO_VOCE, { text: 'Oi, tudo bem? O que deseja? Sou seu bot automático!' })
    }
  })

  if (!state.creds.registered) {
    setTimeout(async () => {
      try {
        const code = await sock.requestPairingCode(NUMERO_BOT)
        console.log('SEU CODIGO DE PAREAMENTO: ' + code)
      } catch (e) { console.log('Erro ao gerar codigo', e) }
    }, 3000)
  }

  sock.ev.on('messages.upsert', async ({ messages }) => {
    const m = messages[0]
    if (!m.message || m.key.fromMe) return
    const texto = (m.message.conversation || m.message.extendedTextMessage?.text || '').toLowerCase()
    const de = m.key.remoteJid
    if (texto.includes('oi') || texto.includes('bom dia') || texto.includes('boa tarde') || texto.includes('boa noite') || texto.includes('tudo bem')) {
      await sock.sendMessage(de, { text: 'Oi, tudo bem? O que deseja?' })
    }
  })
}
start()
