# Minha Estante — como publicar

## 1. Publicar no GitHub Pages (igual aos outros apps)
1. No GitHub, crie um repositório novo chamado `estante` (público).
2. Envie todos os arquivos desta pasta (Add file → Upload files):
   `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`
3. Settings → Pages → Branch `main` / pasta `/ (root)` → Save.
4. Em alguns minutos o app abre em **vivirosasjc.github.io/estante**
5. No celular, abra o endereço e use "Adicionar à tela inicial".

Sem Firebase, o app já funciona e guarda tudo **no aparelho**.

## 2. (Opcional) Sincronizar celular e computador com o Firebase
Dá para usar o mesmo projeto Firebase dos outros apps.

1. Abra o `index.html` e, perto do começo do `<script>`, troque
   `const FIREBASE_CONFIG = null;`
   pela mesma configuração `firebaseConfig` que está no app de finanças/ateliê.
2. No Console do Firebase → Authentication → Sign-in method: deixe o **Google** ativado
   (Authentication → Settings → Authorized domains já deve ter `vivirosasjc.github.io`).
3. No Firestore → Regras, **acrescente** este bloco dentro de `match /databases/{database}/documents { ... }`,
   sem apagar as regras que já existem:

```
match /estante/{uid}/{doc=**} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
```

4. Publique o `index.html` alterado. No app: ⚙ Configurações → Entrar com Google.
   Os livros que já estavam no aparelho são enviados para a nuvem automaticamente.

## 3. Atualizar o app no futuro
Ao trocar arquivos, abra o `sw.js` e mude `minha-estante-v1` para `v2`, `v3`...
Assim o celular pega a versão nova.

## Cópia de segurança
⚙ Configurações → Baixar cópia (arquivo .json). Para voltar: Restaurar cópia.
