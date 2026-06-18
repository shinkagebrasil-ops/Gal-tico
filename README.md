# SHIN KAGE SECURE PTT - PWA

Versão Web Progressiva (PWA) do rádio Push-to-Talk criptografado estilo Nextel.

## ⚠️ Importante: HTTPS é obrigatório para PWA

PWAs modernas exigem **HTTPS** para:
- Instalar o app (Add to Home Screen)
- Usar Service Worker
- Acessar APIs sensíveis como microfone de forma confiável
- Funcionar em produção

---

## Como rodar localmente com HTTPS

### Opção 1: Mais Fácil (Recomendada para desenvolvimento)

```bash
# 1. Instale o serve (se ainda não tiver)
npm install -g serve

# 2. Entre na pasta do PWA
cd shin-kage-ptt-pwa

# 3. Rode com HTTPS
npx serve . --ssl
```

Depois acesse: `https://localhost:3000`

> Nota: O navegador vai mostrar aviso de certificado auto-assinado. Clique em "Avançado" → "Continuar".

### Opção 2: Com mkcert (Melhor experiência - Sem avisos)

```bash
# Instale mkcert (uma única vez)
# macOS:
brew install mkcert
mkcert -install

# Windows (usando Chocolatey):
choco install mkcert
mkcert -install

# Linux:
sudo apt install libnss3-tools
brew install mkcert   # ou siga instruções oficiais

# Gere certificado local
mkcert localhost 127.0.0.1 ::1

# Rode o servidor com os certificados gerados
npx serve . --ssl-cert ./localhost.pem --ssl-key ./localhost-key.pem
```

### Opção 3: Usando Python (Simples)

```bash
cd shin-kage-ptt-pwa

# HTTPS com Python (mais avançado)
python -m http.server 8443
```

Depois use `mkcert` + `stunnel` ou `ngrok` para HTTPS.

---

## Deploy em Produção (HTTPS Automático)

### Recomendado: Vercel (Mais fácil)

1. Acesse [vercel.com](https://vercel.com)
2. Faça login com GitHub
3. Clique em **"Add New Project"**
4. Importe a pasta `shin-kage-ptt-pwa` (ou arraste a pasta)
5. Deploy automático com **HTTPS grátis** + domínio customizado

Ou via CLI:

```bash
npm i -g vercel
cd shin-kage-ptt-pwa
vercel
```

### Alternativa: Netlify

1. Acesse [netlify.com](https://netlify.com)
2. Drag & drop da pasta `shin-kage-ptt-pwa`
3. HTTPS automático + CDN global

---

## Melhorias Futuras Recomendadas

- Adicionar Service Worker para cache offline
- Implementar criptografia real no navegador (Web Crypto API)
- Adicionar botão de instalação PWA nativo
- Melhorar tratamento de erro quando microfone é negado

---

## Estrutura

```
shin-kage-ptt-pwa/
├── index.html          # App completo (standalone)
├── manifest.json       # Configuração PWA
└── README.md           # Este arquivo
```

O app é **100% estático** — não precisa de backend.

---

**Dica**: Para desenvolvimento diário, use `npx serve . --ssl`.  
Para produção, use **Vercel** ou **Netlify**.

Qualquer dúvida sobre deploy ou HTTPS, é só pedir.
