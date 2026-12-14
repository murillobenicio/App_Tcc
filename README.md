# Protótipo mobile de TCC

Projeto acadêmico que implementa login local com SQLite, persistência da sessão e navegação entre telas protegidas.

## Funcionalidades

- Consulta dos usuários de demonstração em um banco SQLite no dispositivo.
- Restauração da sessão com AsyncStorage ao reabrir o aplicativo.
- Navegação após o login e opção de sair da sessão. As telas de lista e pagamento são esboços de interface.

## Tecnologias

JavaScript, React Native, Expo SDK 51, Expo Router, Expo SQLite e AsyncStorage.

## Compatibilidade

**🔴 Instalação original bloqueada.** Expo SDK 51 (`~51.0.24` no manifesto e `51.0.24` no lockfile), React Native `0.74.3`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=18`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

O manifesto declara `"undefined": "@expo/vector-icons/Ionicons"`. O npm interpreta esse valor como uma pasta local e falha com `ENOENT` procurando `Ionicons/package.json`. `Ionicons` é um caminho de importação do pacote `@expo/vector-icons`. Em uma cópia temporária, remover a entrada e atualizar só o lockfile eliminou o vínculo inválido. O aplicativo usa Expo Router, SQLite e AsyncStorage.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/App_Tcc.git
cd App_Tcc
# Correção local da instalação histórica
npm pkg delete dependencies.undefined
npm install --package-lock-only --legacy-peer-deps
npm ci --legacy-peer-deps
npx expo install @expo/vector-icons
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 51 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Após instalar, valide login, reinício, persistência da sessão e saída usando apenas as contas de demonstração. O fluxo de login registra a senha no console; remova esse log antes de trabalhar com usuários reais.

**Verificação de dezembro de 2026.** Erro de instalação reproduzido com Node.js 22.22.1 e npm 9.2.0. A correção do lockfile foi verificada separadamente. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
