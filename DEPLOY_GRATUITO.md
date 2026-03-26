# 🚀 Guia de Deploy Gratuito - Energy Manager

## Serviços Necessários (Todos Gratuitos)

| Serviço | Função | Tier Gratuito |
|---------|--------|---------------|
| **Vercel** | Frontend React | ✅ Ilimitado |
| **Render** | Backend FastAPI | ✅ 750h/mês |
| **MongoDB Atlas** | Banco de Dados | ✅ 512MB |
| **Cloudinary** | Armazenamento | ✅ 25GB/mês |

---

## Passo 1: MongoDB Atlas (Banco de Dados)

1. Acesse https://www.mongodb.com/cloud/atlas
2. Crie uma conta gratuita
3. Crie um cluster **M0 Free**
4. Em **Database Access**, crie um usuário
5. Em **Network Access**, adicione `0.0.0.0/0` (permitir de qualquer IP)
6. Copie a **Connection String**:
   ```
   mongodb+srv://<usuario>:<senha>@cluster0.xxxxx.mongodb.net/energy_manager
   ```

---

## Passo 2: Render (Backend)

1. Acesse https://render.com e crie uma conta
2. Conecte seu repositório GitHub
3. Crie um novo **Web Service**
4. Configure:
   - **Name**: energy-manager-api
   - **Root Directory**: backend
   - **Runtime**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn server:app --host 0.0.0.0 --port $PORT`

5. Adicione as **Environment Variables**:
   ```
   MONGO_URL=mongodb+srv://<usuario>:<senha>@cluster0.xxxxx.mongodb.net/energy_manager
   DB_NAME=energy_manager
   JWT_SECRET=<gere-uma-chave-secreta-de-64-caracteres>
   CORS_ORIGINS=https://seu-app.vercel.app
   CLOUDINARY_CLOUD_NAME=dhcjk7yxf
   CLOUDINARY_API_KEY=124681822128255
   CLOUDINARY_API_SECRET=IsynWkSIW7OUYKxIIkiLHGt24P8
   ```

6. Clique em **Create Web Service**
7. Aguarde o deploy e copie a URL (ex: `https://energy-manager-api.onrender.com`)

---

## Passo 3: Vercel (Frontend)

1. Acesse https://vercel.com e crie uma conta
2. Conecte seu repositório GitHub
3. Importe o projeto
4. Configure:
   - **Framework Preset**: Create React App
   - **Root Directory**: frontend

5. Adicione as **Environment Variables**:
   ```
   REACT_APP_BACKEND_URL=https://energy-manager-api.onrender.com
   ```

6. Clique em **Deploy**
7. Seu app estará em: `https://seu-app.vercel.app`

---

## Passo 4: Atualizar CORS no Render

Após o deploy do Vercel, volte ao Render e atualize:
```
CORS_ORIGINS=https://seu-app.vercel.app
```

---

## ✅ Checklist Final

- [ ] MongoDB Atlas configurado com usuário e IP liberado
- [ ] Backend no Render com todas as variáveis de ambiente
- [ ] Frontend no Vercel com REACT_APP_BACKEND_URL
- [ ] CORS atualizado no Render com URL do Vercel
- [ ] Testar login e cadastro de clientes
- [ ] Testar upload de fatura (Cloudinary)

---

## 🔧 Comandos para Preparar o Código

### Backend (adicionar ao requirements.txt se necessário):
```
cloudinary==1.36.0
```

### Estrutura de Pastas para Deploy:
```
/
├── backend/
│   ├── server.py
│   ├── requirements.txt
│   └── .env (NÃO enviar para GitHub!)
│
└── frontend/
    ├── src/
    ├── public/
    ├── package.json
    └── .env (NÃO enviar para GitHub!)
```

---

## 🔒 Segurança

**NUNCA** suba arquivos `.env` para o GitHub!

Adicione ao `.gitignore`:
```
.env
.env.local
.env.production
```

---

## 💰 Custos

| Serviço | Custo Mensal |
|---------|--------------|
| Vercel | R$ 0,00 |
| Render | R$ 0,00 |
| MongoDB Atlas | R$ 0,00 |
| Cloudinary | R$ 0,00 |
| **Total** | **R$ 0,00** |

---

## 📱 PWA (App Instalável)

O app já está configurado como PWA. Após o deploy:
1. Acesse pelo celular
2. No navegador, clique em "Adicionar à tela inicial"
3. O app funcionará como um aplicativo nativo!

---

## 🆘 Suporte

Se tiver problemas:
1. Verifique os logs no Render (backend)
2. Verifique o console do navegador (frontend)
3. Confirme que todas as variáveis de ambiente estão corretas
