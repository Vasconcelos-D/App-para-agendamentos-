# Agenda AR — Rio Grande Master Clima

Aplicativo web para cadastrar clientes e agendar serviços de ar-condicionado. É feito em HTML, CSS e JavaScript, sem `npm` nem etapa de compilação, com login e sincronização pelo Firebase.

## Funcionalidades

- Login com e-mail e senha, com opção **Mostrar senha**
- Cadastro, edição e exclusão de clientes
- Agendamentos, com opções de concluir, reabrir, editar e excluir
- Atalhos para ligar e abrir o mapa
- Botão flutuante **+** com **Novo agendamento** e **Novo cliente**
- Sincronização entre aparelhos pelo Firestore
- Exportar e restaurar backup
- Foto da empresa no cabeçalho
- Instalável como aplicativo (PWA)

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Telas, estilo e código do app, incluindo a configuração do Firebase |
| `manifest.json` | Nome e ícones do app instalado |
| `sw.js` | Cache para abrir com internet fraca ou sem internet |
| `icon-192.png`, `icon-512.png` | Ícones e logo |
| `firestore.rules` | Cópia de referência das regras (**não é publicada automaticamente**) |

## Configuração do Firebase

Projeto: `rg-master-clima`

1. **Registrar o app Web:** Configurações → Geral → Seus apps → `</>`. O `firebaseConfig` fica no `index.html`.
2. **Ativar o login:** Authentication → Método de login → E-mail/senha.
3. **Criar os usuários:** Authentication → Usuários. Copie o **UID** de cada um.
4. **Publicar as regras:** Firestore → Regras, cole o texto abaixo e clique em **Publicar**.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /empresa/agenda {
      allow read, write: if request.auth != null
        && request.auth.uid in ['UID_DO_USUARIO_1', 'UID_DO_USUARIO_2'];
    }
  }
}
```

> Editar as regras no GitHub **não muda** as permissões. A publicação é feita no console do Firebase.

## Como os dados são guardados

Tudo fica no documento `empresa/agenda`:

- `cl`: clientes
- `ag`: agendamentos
- `foto`: foto da empresa

O aparelho também mantém uma cópia local.

## Publicar uma atualização

1. Faça um backup na aba **Backup**.
2. No GitHub: **Add file → Upload files**.
3. Envie o arquivo com o nome `index.html`, na mesma pasta dos ícones.
4. Clique em **Commit changes**.
5. Aguarde alguns minutos e teste em uma aba anônima.

Abra o app pelo endereço `https` do site, não com dois cliques no arquivo.

## Histórico

| Etapa | O que mudou |
|---|---|
| Original | Dados salvos somente no aparelho |
| Firebase | Login, Firestore e envio dos dados locais para a nuvem |
| Correção | Cadastro recarregava a página por conflito com o formulário de login |
| Visual clean | Cabeçalho claro e cartões mais simples |
| Versão 3 | Login com a logo ao fundo (embutida no arquivo) e Mostrar senha |
| Versão 4 | Layout para tablet, computador e tela deitada (arquivo separado) |
| Versão 5 | Botão flutuante **+**, feito a partir da versão 3 |

**Atenção:** a versão 5 **não inclui** os ajustes da versão 4.

## Problemas comuns

| Mensagem ou sintoma | O que verificar |
|---|---|
| Sem permissão | Regras publicadas no console e UID correto |
| `Failed to fetch dynamically imported module` | Internet, VPN, bloqueador de anúncios ou DNS que impeça `www.gstatic.com` |
| A tela não mudou | Nome e pasta do arquivo, cache do navegador (teste em aba anônima) |
| Não entra | E-mail, senha e método E-mail/senha ativado |

## Segurança

- A `apiKey` do Firebase pode ficar no código. Quem protege os dados são o login e as regras.
- **Nunca envie arquivos de backup ao GitHub**: eles contêm dados de clientes.
- Não coloque senhas no repositório.

## Limites (consultados em dezembro de 2026)

**Firestore, plano grátis:** 1 GiB armazenado, 50.000 leituras, 20.000 gravações e 20.000 exclusões por dia, 10 GiB de saída por mês.

**GitHub Pages:** site de até 1 GB, 100 GB de tráfego por mês (limite flexível) e repositório público no plano grátis. O GitHub informa que o Pages não se destina a hospedar negócios online nem a envio de senhas.

**Limite do app:** como tudo fica em um único documento (máximo de 1 MiB e 40.000 entradas de índice), a estimativa é de 2 a 3 mil registros. Para aumentar, crie em Firestore → Índices → Campo único isenções para os campos `cl` e `ag` da coleção `empresa`.

## Próximos passos sugeridos

- [ ] Juntar o layout responsivo da versão 4 à versão 5
- [ ] Guardar cada cliente e agendamento em um documento separado
- [ ] Criar as isenções de índice
- [ ] Migrar a hospedagem para o Firebase Hosting
- [ ] Testar a sincronização entre dois aparelhos
