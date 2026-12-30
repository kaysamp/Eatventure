# Primeiros passos do projeto da dupla

Este guia leva o projeto da dupla do zero até o app aberto no celular das duas pessoas, com o repositório no GitHub.
Desta vez não tem kit: a dupla cria tudo. A base é a mesma dos kits dos Projetos 6 e 7, que vocês já conhecem:

- **Expo Router:** cada arquivo da pasta `app/` é uma tela
- **Pilha e abas:** as telas que abrem por cima e a barra de baixo
- **Tema claro e escuro:** todas as cores num lugar só, o `tokens.js`
- **Atalho `@`:** `import { Tela } from '@/components/ui'` funciona em qualquer pasta

No fim dos primeiros passos, o projeto fica assim:

```plaintext
nome-do-app/
  app/                    as telas (cada arquivo é uma rota do Expo Router)
    _layout.js            o tema e a pilha, em volta de todas as telas
    (abas)/
      _layout.js          a barra de abas
      index.js            a aba Início
      sobre.js            a aba Sobre
  src/
    components/ui/        as peças do app: a Tela e as que a dupla criar
    data/equipe.js        o nome do app, a frase e a dupla
    theme/                as cores, os espaços, o tema claro e escuro e a aparência da navegação
  assets/                 o ícone e a imagem de abertura
  app.json                o nome, o ícone e as configurações do app
  jsconfig.json           o atalho @
  package.json            os pacotes e a porta de entrada do app
  README.md               a vitrine do repositório
```

## Quem faz o quê

- **Pessoa A**, quem cuida do repositório: faz do Passo 1 ao Passo 8, no computador dela. A Pessoa B senta junto e acompanha.
- **Pessoa B:** entra no Passo 9, no próprio computador.

Combinem quem é a Pessoa A antes de começar.

## Passo 0: o que precisa estar pronto

| O quê | Como conferir | Está certo quando |
|---|---|---|
| Node | no terminal, `node -v` | aparece a versão, como `v22.16.0` |
| Git | no terminal, `git --version` | aparece a versão, como `git version 2.47.1` |
| Expo Go | na loja do celular | está instalado e atualizado |
| Conta Expo | no Expo Go, o ícone de pessoa | você entrou na sua conta |
| GitHub | em github.com | você entrou na sua conta |

Se o terminal responder que `node` ou `git` "não é reconhecido", chame o instrutor antes de seguir.

## Passo 1: criar o projeto

**Pronto quando:** o terminal termina com `Your project is ready!` e o VS Code abre a pasta do app.

1. Escolham o nome da pasta: minúsculas, sem acento e sem espaço, com hífen entre as palavras, como `pet-feliz`, nunca `Pet Feliz`
2. No terminal, entre na pasta dos projetos, a mesma dos outros projetos do curso
3. Rode o comando abaixo, com o nome de vocês no lugar de `nome-do-app`
4. Espere: ele baixa uns 500 pacotes e leva um ou dois minutos
5. Rode `code nome-do-app`, com o nome de vocês, para abrir a pasta no VS Code

```bash
npx create-expo-app@latest nome-do-app --template blank@sdk-58
```

| Pedaço | O que faz |
|---|---|
| `npx` | roda um programa da internet sem instalar no computador |
| `create-expo-app@latest` | o programa que cria projetos Expo, na versão mais nova |
| `nome-do-app` | o nome da pasta nova, que também vira o nome do projeto |
| `--template blank@sdk-58` | o modelo do projeto: `blank` é o projeto vazio, em JavaScript; `sdk-58` é a versão do Expo dos kits e do Expo Go |

Sem o `@sdk-58`, o projeto nasce com a versão mais nova do Expo no dia, que pode ser diferente da dos kits e do Expo Go.

No fim, o terminal sugere `npm audit fix --force`: não rode. Ele troca as versões dos pacotes e quebra o projeto.

O `create-expo-app` deixou estes arquivos na pasta:

| Arquivo | O que é |
|---|---|
| `App.js` e `index.js` | a tela de exemplo e a porta de entrada antiga; saem no Passo 4 |
| `app.json` | o cartão de identidade do app: o nome, o ícone e as cores |
| `package.json` | a lista de ingredientes: os pacotes e os scripts |
| `package-lock.json` | a nota fiscal: as versões exatas de cada pacote; vai junto para o GitHub |
| `node_modules/` | os pacotes baixados; fica fora do GitHub |
| `assets/` | o ícone e a imagem de abertura do app |
| `.gitignore` | o que o Git deixa fora das fotos; já vem pronto |
| `AGENTS.md` e `.claude/` | instruções para assistentes de IA; saem no Passo 4 |
| `LICENSE` | a licença do código; pode ficar |
| `.git/`, escondida | o álbum do Git: o `create-expo-app` já fez o `git init` e a primeira foto |

## Passo 2: o app vazio no celular

Antes de mexer em qualquer coisa, confira que o projeto que acabou de nascer abre no celular.

**Pronto quando:** o celular mostra o texto `Open up App.js to start working on your app!` no fundo branco.

1. No terminal do VS Code, rode `npx expo whoami`
2. Se aparecer `Not logged in`, rode `npx expo login` e entre com a sua conta no navegador que abrir
3. Confira que o Expo Go está na mesma conta: o ícone de pessoa, no canto de cima
4. Rode `npx expo start` e espere o QR code
5. Leia o QR code do jeito do seu celular, como na tabela
6. Desligue o servidor com <kbd>Ctrl</kbd> + <kbd>C</kbd>

| Celular | Como ler o QR code |
|---|---|
| Android | no Expo Go, toque em **Scan QR code** e aponte para o terminal |
| iPhone | aponte a câmera para o terminal e toque no aviso para abrir no Expo Go |

O celular e o computador precisam estar no mesmo Wi-Fi. Se o QR code não abrir, rode `npx expo start --tunnel`: o app vai pela internet, e na primeira vez o terminal pede para instalar o `@expo/ngrok`. Responda `Y`.

## Passo 3: instalar o Expo Router e as peças do tema

**Pronto quando:** o terminal termina com `Added config plugins: expo-router, expo-font`.

1. No terminal do VS Code, na pasta do app, rode o comando abaixo, numa linha só
2. Espere terminar

```bash
npx expo install expo-router react-native-safe-area-context react-native-screens expo-linking expo-constants expo-system-ui expo-font @expo/vector-icons react-dom react-native-web @expo/metro-runtime
```

O **`npx expo install`** escolhe, de cada pacote, a versão que combina com o SDK 58, como pedir o carregador do mesmo modelo do celular. O `npm install nome-do-pacote` pega a versão mais nova, que pode não combinar. Por isso, neste projeto, pacote novo entra sempre pelo `npx expo install`.

| Pacote | Para que serve |
|---|---|
| `expo-router` | as telas por arquivo, a pilha e as abas |
| `react-native-safe-area-context` | a área segura, longe do entalhe e das barras do celular; a `Tela` usa |
| `react-native-screens` | as telas nativas que a pilha usa por baixo |
| `expo-linking` e `expo-constants` | os endereços das telas e os dados do `app.json`; o Expo Router precisa dos dois |
| `expo-system-ui` | o fundo do sistema acompanha o tema claro e escuro |
| `expo-font` e `@expo/vector-icons` | os ícones do Ionicons |
| `react-dom`, `react-native-web` e `@expo/metro-runtime` | abrir o app no navegador, com a tecla `w` no terminal do `npx expo start` |

O comando também acrescentou ao `app.json` as linhas `"plugins": ["expo-router", "expo-font"]`.

Se o app for guardar dados no celular, como no E43, instale também o AsyncStorage:

```bash
npx expo install @react-native-async-storage/async-storage
```

## Passo 4: a porta de entrada e a identidade do app

**Pronto quando:** a raiz do projeto não tem mais `App.js`, `index.js`, `AGENTS.md` nem `.claude`, e o `package.json` diz `"main": "expo-router/entry"`.

1. No painel do VS Code, apague o `App.js`, o `index.js`, o `AGENTS.md` e a pasta `.claude`: botão direito, **Delete**
2. No `package.json`, troque a linha `"main": "index.js",` pela linha abaixo
3. Troque todo o `app.json` pelo bloco mais abaixo, com o nome de vocês nas três linhas da tabela
4. Na raiz, ao lado do `package.json`, crie o arquivo `jsconfig.json` e digite nele o último bloco

```json
"main": "expo-router/entry",
```

O **`main`** diz por onde o app começa. Antes era o `index.js`, que chamava o `App.js`. Agora quem começa é o Expo Router: ele lê a pasta `app/` e monta uma tela para cada arquivo. O `AGENTS.md` sai porque fala de uma pasta `src/app`, que não é a deste projeto.

```json
{
  "expo": {
    "name": "Pet Feliz",
    "slug": "pet-feliz",
    "scheme": "petfeliz",
    "version": "1.0.0",
    "orientation": "default",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "automatic",
    "ios": {
      "supportsTablet": true
    },
    "android": {
      "adaptiveIcon": {
        "backgroundColor": "#E6F4FE",
        "foregroundImage": "./assets/android-icon-foreground.png",
        "backgroundImage": "./assets/android-icon-background.png",
        "monochromeImage": "./assets/android-icon-monochrome.png"
      }
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "plugins": [
      "expo-router",
      "expo-font"
    ]
  }
}
```

| Linha | O que é | No exemplo |
|---|---|---|
| `name` | o nome que aparece embaixo do ícone; pode ter acento e espaço | `Pet Feliz` |
| `slug` | o nome do projeto no Expo: o mesmo da pasta | `pet-feliz` |
| `scheme` | o endereço do app para os links, como `petfeliz://`; só letras minúsculas, sem hífen | `petfeliz` |

As outras linhas mudaram em relação ao que o `create-expo-app` fez: o **`userInterfaceStyle`** `automatic` deixa o app seguir o tema do celular (com `light`, ele fica sempre claro), e o **`orientation`** `default` deixa o app deitar junto com o celular.

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

O **`jsconfig.json`** cria o atalho: o `@` quer dizer a pasta `src/`. Assim, `import { Tela } from '@/components/ui'` funciona em qualquer arquivo, em qualquer pasta, sem `../../`.

A partir daqui, o app só volta a abrir no Passo 7: a porta de entrada nova ainda não tem telas.

## Passo 5: o tema

**Pronto quando:** a pasta `src/theme/` tem os quatro arquivos: `tokens.js`, `TemaContext.js`, `navegacao.js` e `index.js`.

1. Na raiz, crie a pasta `src` e, dentro dela, a pasta `theme`
2. Em `src/theme/`, crie os quatro arquivos e digite em cada um o bloco dele
3. Se quiserem outra cor para o app, troquem as duas linhas `primaria` por um dos pares do comentário do `tokens.js`

`src/theme/tokens.js`, o único arquivo do app com códigos de cor:

```jsx
// Tokens de design do app: o único arquivo com códigos de cor.
// Cada cor tem um papel (fundo, texto, primaria...). Os dois temas usam os mesmos nomes.
//
// Quer outra cor primária? Troque as duas linhas "primaria" por um destes pares
// (claro | escuro), todos com contraste de pelo menos 4,5 : 1 nos dois temas:
//   verde  '#0f766e' | '#5eead4'  (o que já está)
//   roxo   '#6d28d9' | '#c4b5fd'
//   azul   '#1d4ed8' | '#93c5fd'
//   rosa   '#be185d' | '#f9a8d4'

export const cores = {
  claro: {
    fundo: '#f7f4ef', // atrás de tudo
    superficie: '#ffffff', // cartões, campos e barras
    borda: '#e2dbd1', // contornos e divisórias
    texto: '#1f1a14', // texto principal
    textoSuave: '#5c5348', // texto de apoio (rótulos, datas)
    primaria: '#0f766e', // a cor do app: botões, links e destaques
    sobreCor: '#ffffff', // texto em cima de uma cor forte (botão, selo)
    sucesso: '#15803d',
    alerta: '#b45309',
    perigo: '#b91c1c',
  },
  escuro: {
    fundo: '#15120f',
    superficie: '#211d19',
    borda: '#3d362f',
    texto: '#f4efe8',
    textoSuave: '#b8ad9f',
    primaria: '#5eead4',
    sobreCor: '#15120f',
    sucesso: '#4ade80',
    alerta: '#fbbf24',
    perigo: '#f87171',
  },
};

// Espaços (padding, margin e gap), de 4 em 4
export const espaco = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 };

// Arredondamento dos cantos (borderRadius)
export const raio = { sm: 8, md: 12, lg: 20, redondo: 999 };

// Tamanhos de letra (fontSize)
export const fonte = { pequena: 13, corpo: 16, subtitulo: 18, titulo: 24, destaque: 28 };
```

Cada cor tem nome de **papel**, não de cor: `texto`, e não `preto`. No tema escuro, o `texto` é claro, e as telas não mudam nada: pedem `cores.texto` e recebem a cor do tema da vez.

`src/theme/TemaContext.js`, o quadro de avisos do tema, que todas as telas leem:

```jsx
// Tema claro e escuro, compartilhado por todas as telas (o "quadro de avisos" do app).
// O TemaProvider fica em app/_layout.js, em volta do app inteiro.
// Em qualquer tela ou componente:
//   const { cores, escuro, alternarTema } = useTema();
//   cores         as cores do tema da vez (cores.texto, cores.primaria...)
//   escuro        true no tema escuro, false no claro
//   alternarTema  troca para o outro tema
// O app começa no tema do celular e acompanha quando ele muda.
import { createContext, useContext, useEffect, useState } from 'react';
import { useColorScheme } from 'react-native';
import { cores } from './tokens';

const TemaContext = createContext(null);

export function TemaProvider({ children }) {
  const sistema = useColorScheme(); // 'light' ou 'dark'
  const [escuro, setEscuro] = useState(sistema === 'dark');

  // a pessoa trocou o tema do celular: o app acompanha
  useEffect(() => {
    setEscuro(sistema === 'dark');
  }, [sistema]);

  function alternarTema() {
    setEscuro(!escuro);
  }

  const valor = {
    cores: escuro ? cores.escuro : cores.claro,
    escuro,
    alternarTema,
  };
  return <TemaContext.Provider value={valor}>{children}</TemaContext.Provider>;
}

export function useTema() {
  const valor = useContext(TemaContext);
  if (!valor) throw new Error('useTema só funciona dentro do TemaProvider (veja app/_layout.js)');
  return valor;
}
```

`src/theme/navegacao.js`, as cores da pilha e das abas:

```jsx
// Aparência da pilha e das abas nas cores do tema. Use nos arquivos _layout.js:
//   <Stack screenOptions={opcoesDaPilha(cores)}>
//   <Tabs screenOptions={opcoesDasAbas(cores)}>
//   <Tabs.Screen name="index" options={{ title: 'Início', tabBarIcon: iconeDaAba('home-outline') }} />
import { Ionicons } from '@expo/vector-icons';

// cabeçalho e fundo das telas da pilha
export function opcoesDaPilha(cores) {
  return {
    headerStyle: { backgroundColor: cores.superficie },
    headerTintColor: cores.primaria,
    headerTitleStyle: { color: cores.texto },
    headerShadowVisible: false,
    contentStyle: { backgroundColor: cores.fundo },
  };
}

// barra de abas embaixo; cada tela de aba desenha o próprio topo (headerShown: false)
export function opcoesDasAbas(cores) {
  return {
    headerShown: false,
    tabBarActiveTintColor: cores.primaria,
    tabBarInactiveTintColor: cores.textoSuave,
    tabBarStyle: { backgroundColor: cores.superficie, borderTopColor: cores.borda },
    sceneStyle: { backgroundColor: cores.fundo },
  };
}

// o ícone de uma aba: as abas chamam esta função com a cor e o tamanho da vez
export function iconeDaAba(nome) {
  return ({ color, size }) => <Ionicons name={nome} size={size} color={color} />;
}
```

`src/theme/index.js`, tudo do tema num import só:

```jsx
// Tudo do tema num import só:
//   import { espaco, fonte, raio, useTema } from '@/theme';
export { cores, espaco, fonte, raio } from './tokens';
export { TemaProvider, useTema } from './TemaContext';
export { iconeDaAba, opcoesDaPilha, opcoesDasAbas } from './navegacao';
```

O `index.js` é a recepção da pasta: quem escreve `from '@/theme'` chega nele, e ele entrega o que está nos outros três arquivos.

## Passo 6: a Tela e os dados do app

**Pronto quando:** existem `src/components/ui/Tela.js`, `src/components/ui/index.js` e `src/data/equipe.js`.

1. Em `src`, crie a pasta `components` e, dentro dela, a pasta `ui`
2. Em `src/components/ui/`, crie o `Tela.js` e o `index.js` e digite os blocos deles
3. Em `src`, crie a pasta `data` e, dentro dela, o arquivo `equipe.js`
4. No `equipe.js`, troque os valores pelos de vocês, com o usuário do GitHub sem o `@`

`src/components/ui/Tela.js`, o chão de toda tela:

```jsx
// Tela: o chão de cada tela, com o fundo do tema e a área segura (longe do notch e da barra de status).
// Props:
//   children      o conteúdo da tela
//   rolar         true: o conteúdo rola (fica num ScrollView). Com FlatList, deixe sem rolar
//   comCabecalho  true nas telas que a pilha abre com cabeçalho (Detalhe, Cadastro): o cabeçalho
//                 já protege o topo, então a Tela protege só as laterais e a parte de baixo
//   style         estilo extra para o conteúdo
// A Tela já põe padding de 16 (espaco.md) e gap de 16 entre os blocos e, em tela larga,
// centraliza o conteúdo com até 960 de largura. Com rolar, o teclado não cobre os campos.
import { KeyboardAvoidingView, ScrollView, StyleSheet, View } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import { espaco, useTema } from '@/theme';

export default function Tela({ children, rolar = false, comCabecalho = false, style }) {
  const { cores } = useTema();
  const bordas = comCabecalho ? ['left', 'right', 'bottom'] : ['top', 'left', 'right'];

  return (
    <SafeAreaView edges={bordas} style={[estilos.tela, { backgroundColor: cores.fundo }]}>
      {rolar ? (
        <KeyboardAvoidingView behavior="padding" style={estilos.tela}>
          <ScrollView
            contentContainerStyle={[estilos.conteudo, estilos.rolando, style]}
            keyboardShouldPersistTaps="handled"
          >
            {children}
          </ScrollView>
        </KeyboardAvoidingView>
      ) : (
        <View style={[estilos.tela, estilos.conteudo, style]}>{children}</View>
      )}
    </SafeAreaView>
  );
}

const estilos = StyleSheet.create({
  tela: { flex: 1 },
  conteudo: {
    width: '100%',
    maxWidth: 960,
    alignSelf: 'center',
    padding: espaco.md,
    gap: espaco.md,
  },
  rolando: { paddingBottom: espaco.xl },
});
```

`src/components/ui/index.js`, a vitrine das peças:

```jsx
// As peças do app, num import só:
//   import { Tela } from '@/components/ui';
// Cada peça nova da dupla ganha uma linha aqui.
export { default as Tela } from './Tela';
```

`src/data/equipe.js`, quem é o app e quem faz:

```jsx
// Quem é o app e quem faz. As telas Início e Sobre leem daqui.

export const nomeDoApp = 'Nome do app';

export const frase = 'Uma frase com o problema que o app resolve';

export const equipe = [
  { nome: 'Pessoa 1', github: 'usuario-1' },
  { nome: 'Pessoa 2', github: 'usuario-2' },
];
```

A lista `equipe` é uma fileira de fichas: cada ficha tem o `nome` e o `github` de uma pessoa da dupla.

## Passo 7: as telas, a pilha e as abas

**Pronto quando:** o celular mostra duas abas embaixo, Início (a casa) e Sobre (o "i"), e o botão da Sobre troca o tema.

1. Na raiz, crie a pasta `app` e o arquivo `app/_layout.js`, com o primeiro bloco
2. Dentro de `app`, crie a pasta `(abas)`, com os parênteses
3. Em `app/(abas)/`, crie o `_layout.js`, o `index.js` e o `sobre.js`, com os outros três blocos
4. No terminal, rode `npx expo start -c` e leia o QR code
5. Abra a aba Sobre e toque no botão de tema

`app/_layout.js`, o que envolve todas as telas:

```jsx
// Layout raiz: o que envolve todas as telas do app.
//   TemaProvider  o tema claro ou escuro, para todas as telas
//   Stack         a pilha de telas: a tela nova entra por cima, voltar tira a de cima
import { Stack } from 'expo-router';
import { StatusBar } from 'expo-status-bar';
import { opcoesDaPilha, TemaProvider, useTema } from '@/theme';

// A pilha fica num componente separado porque precisa do useTema(),
// que só funciona dentro do TemaProvider.
function Pilha() {
  const { cores, escuro } = useTema();
  return (
    <>
      <StatusBar style={escuro ? 'light' : 'dark'} />
      <Stack screenOptions={opcoesDaPilha(cores)}>
        <Stack.Screen name="(abas)" options={{ headerShown: false }} />
      </Stack>
    </>
  );
}

export default function LayoutRaiz() {
  return (
    <TemaProvider>
      <Pilha />
    </TemaProvider>
  );
}
```

`app/(abas)/_layout.js`, a barra de abas:

```jsx
// As abas do app: a barra embaixo, como as abas de um fichário.
// Cada tela de aba é um arquivo desta pasta: index.js é a primeira.
import { Tabs } from 'expo-router/js-tabs';
import { iconeDaAba, opcoesDasAbas, useTema } from '@/theme';

export default function LayoutAbas() {
  const { cores } = useTema();
  return (
    <Tabs screenOptions={opcoesDasAbas(cores)}>
      <Tabs.Screen name="index" options={{ title: 'Início', tabBarIcon: iconeDaAba('home-outline') }} />
      <Tabs.Screen name="sobre" options={{ title: 'Sobre', tabBarIcon: iconeDaAba('information-circle-outline') }} />
    </Tabs>
  );
}
```

`app/(abas)/index.js`, a aba Início:

```jsx
// Tela Início: a primeira tela do app (a rota "/", por isso o arquivo se chama index.js).
import { StyleSheet, Text, View } from 'react-native';
import { Tela } from '@/components/ui';
import { frase, nomeDoApp } from '@/data/equipe';
import { espaco, fonte, useTema } from '@/theme';

export default function Inicio() {
  const { cores } = useTema();
  return (
    <Tela>
      <View style={estilos.topo}>
        <Text accessibilityRole="header" style={[estilos.titulo, { color: cores.texto }]}>
          {nomeDoApp}
        </Text>
        <Text style={[estilos.frase, { color: cores.textoSuave }]}>{frase}</Text>
      </View>
    </Tela>
  );
}

const estilos = StyleSheet.create({
  topo: { gap: espaco.xs },
  titulo: { fontSize: fonte.titulo, fontWeight: 'bold' },
  frase: { fontSize: fonte.corpo },
});
```

`app/(abas)/sobre.js`, a aba Sobre:

```jsx
// Tela Sobre: o nome do app, a frase, a dupla e o botão de tema (a rota "/sobre").
// Ela lê tudo de src/data/equipe.js: a dupla muda os dados lá, não aqui.
import { Pressable, StyleSheet, Text, View } from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { Tela } from '@/components/ui';
import { equipe, frase, nomeDoApp } from '@/data/equipe';
import { espaco, fonte, raio, useTema } from '@/theme';

export default function Sobre() {
  const { cores, escuro, alternarTema } = useTema();

  return (
    <Tela rolar>
      <Text accessibilityRole="header" style={[estilos.titulo, { color: cores.texto }]}>
        {nomeDoApp}
      </Text>
      <Text style={[estilos.texto, { color: cores.textoSuave }]}>{frase}</Text>

      <View style={[estilos.cartao, { backgroundColor: cores.superficie, borderColor: cores.borda }]}>
        <Text style={[estilos.subtitulo, { color: cores.texto }]}>Dupla</Text>
        {equipe.map((pessoa) => (
          <Text key={pessoa.github} style={[estilos.texto, { color: cores.texto }]}>
            {pessoa.nome} · github.com/{pessoa.github}
          </Text>
        ))}
      </View>

      <Pressable
        onPress={alternarTema}
        accessibilityRole="button"
        style={({ pressed }) => [
          estilos.botao,
          { backgroundColor: cores.primaria },
          pressed && estilos.apertado,
        ]}
      >
        <Ionicons name={escuro ? 'sunny-outline' : 'moon-outline'} size={20} color={cores.sobreCor} />
        <Text style={[estilos.textoBotao, { color: cores.sobreCor }]}>
          {escuro ? 'Usar tema claro' : 'Usar tema escuro'}
        </Text>
      </Pressable>
    </Tela>
  );
}

const estilos = StyleSheet.create({
  titulo: { fontSize: fonte.titulo, fontWeight: 'bold' },
  subtitulo: { fontSize: fonte.subtitulo, fontWeight: 'bold' },
  texto: { fontSize: fonte.corpo },
  cartao: { padding: espaco.md, gap: espaco.sm, borderRadius: raio.md, borderWidth: 1 },
  botao: {
    minHeight: 48,
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    gap: espaco.sm,
    borderRadius: raio.md,
  },
  apertado: { opacity: 0.7 },
  textoBotao: { fontSize: fonte.corpo, fontWeight: 'bold' },
});
```

Como as peças se encaixam:

| Arquivo | O que faz |
|---|---|
| `app/_layout.js` | põe o `TemaProvider` em volta de tudo e liga a pilha; a linha `(abas)` diz que a primeira carta da pilha é a pasta das abas, sem cabeçalho |
| `app/(abas)/_layout.js` | a barra de baixo: cada `Tabs.Screen` é uma aba; o `name` é o nome do arquivo, o `title` é o texto da aba e o `iconeDaAba` desenha o ícone |
| `app/(abas)/index.js` | a Início, a rota `/`; o `index` é sempre a primeira tela da pasta |
| `app/(abas)/sobre.js` | a Sobre, a rota `/sobre`; o `.map` desenha uma linha para cada pessoa da dupla, e o `Pressable` troca o tema no toque |

A pasta com parênteses, `(abas)`, junta as telas das abas sem entrar no endereço: a Sobre é `/sobre`, e não `/abas/sobre`.

O **`-c`** do `npx expo start -c` limpa o que o Metro guardou de antes. Rode com ele sempre que criar, mover ou renomear arquivos dentro de `app/`.

## Passo 8: o repositório da dupla no GitHub

**Pronto quando:** o GitHub mostra os arquivos do projeto, com o `.gitignore` e sem `node_modules`, e a Pessoa B tem um convite de colaboradora.

1. Na raiz, crie o `README.md` com o modelo abaixo e troque os textos pelos de vocês
2. Abra o `.gitignore` e confira que ele tem as linhas `node_modules/`, `.expo/` e `dist/`
3. No GitHub, clique em **New repository**
4. Dê o nome da pasta, como `pet-feliz`, escolha **Public**, deixe sem README e clique em **Create repository**
5. No terminal do VS Code, rode os comandos abaixo, um por vez, com o seu usuário e o nome do app no endereço
6. Recarregue a página do repositório e confira os arquivos
7. No repositório, abra **Settings**, depois **Collaborators**, e clique em **Add people**
8. Digite o usuário do GitHub da Pessoa B, escolha a pessoa e clique em **Add ... to this repository**

````markdown
# Pet Feliz

Uma frase com o problema que o app resolve.

## A dupla

- Pessoa 1 · github.com/usuario-1
- Pessoa 2 · github.com/usuario-2

## Como rodar

```bash
npm install
npx expo start
```

Abra o Expo Go no celular e leia o QR code. O celular e o computador precisam estar no mesmo Wi-Fi.
Se o QR code não abrir, rode `npx expo start --tunnel`.

## Telas

- Início: o que ela mostra
- Sobre: o nome do app, a dupla e o botão de tema

## Prints

Os prints das telas entram aqui.

## Feito com

Expo SDK 58, React Native e Expo Router.
````

```bash
git add .
git commit -m "Projeto criado com Expo Router, tema e abas"
git branch -M main
git remote add origin https://github.com/usuario/pet-feliz.git
git push -u origin main
```

| Linha | O que ela diz |
|---|---|
| `git add .` | "separe tudo o que mudou para a próxima foto" |
| `git commit -m "..."` | "tire a foto, com esta legenda" |
| `git branch -M main` | "a branch se chama `main`": o `create-expo-app` deu o nome `master`, e o GitHub e o curso usam `main` |
| `git remote add origin ...` | "o álbum na nuvem fica neste endereço" |
| `git push -u origin main` | "mande as fotos para a nuvem"; o `-u` grava o destino, e da próxima vez basta `git push` |

Não tem `git init`: o `create-expo-app` já fez. O `git add .` mostra uma linha `LF will be replaced by CRLF` por arquivo: é aviso do Windows, não erro.

Para que ninguém mande nada direto para a `main`, a Pessoa A liga a regra do E42. **Pronto quando:** em **Rulesets**, aparece `main protegida`, com **Active**.

1. No repositório, abra **Settings**, **Rules** e **Rulesets**
2. Clique em **New ruleset** e **New branch ruleset**
3. Em **Ruleset Name**, digite `main protegida`
4. Em **Enforcement status**, escolha **Active**
5. Em **Target branches**, clique em **Add target** e **Include default branch**, a `main`
6. Deixe marcadas **Restrict deletions** e **Block force pushes**
7. Marque **Require a pull request before merging** e, em **Required approvals**, escolha 1
8. Clique em **Create**

## Passo 9: a Pessoa B entra no projeto

**Pronto quando:** o app abre no celular da Pessoa B, com as duas abas.

1. No e-mail "invited you to collaborate", clique em **View invitation** e **Accept invitation**
2. No repositório, abra o botão verde **Code**, aba **HTTPS**, e copie o endereço
3. No terminal, na pasta dos projetos, digite `git clone` e cole o endereço
4. Digite `cd pet-feliz`, com o nome do app
5. Digite `npm install`
6. Digite `npx expo start` e leia o QR code

Sem o e-mail, abra `github.com/usuario/pet-feliz/invitations`, com o usuário da Pessoa A e o nome do repositório.

O `git clone` baixa o projeto e o histórico, mas não os pacotes: a pasta `node_modules` ficou fora do GitHub. O `npm install`, sem nome de pacote, baixa as versões exatas do `package-lock.json`, as mesmas do computador da Pessoa A.

## O dia a dia da dupla

Como no E42, cada tarefa vira uma branch, e a outra pessoa revisa antes de juntar à `main`.

**Começo da tarefa:** atualize a `main` e crie a branch da tarefa, com nome em minúsculas e hífen.

```bash
git switch main
git pull
git switch -c tela-cadastro
```

**Durante a tarefa:** a cada passo que funciona no celular, uma foto. A primeira vez manda a branch para o GitHub com `-u`; as seguintes, só `git push`.

```bash
git add .
git commit -m "Tela de cadastro com o campo de nome"
git push -u origin tela-cadastro
```

**Fim da tarefa:**

1. Quem fez: no GitHub, clique em **Compare & pull request**
2. Confira `base: main` e, em `compare:`, a sua branch
3. Escreva o título e, na descrição, o que muda e como testar
4. Em **Reviewers**, escolha a outra pessoa da dupla e clique em **Create pull request**
5. Quem revisa: rode a branch no próprio celular, com os comandos abaixo
6. Quem revisa: no pull request, clique em **Review changes**, **Approve** e **Submit review**
7. Quem fez, depois de aprovado: clique em **Merge pull request**, **Confirm merge** e **Delete branch**
8. As duas pessoas, no terminal: `git switch main` e `git pull`

```bash
git fetch
git switch tela-cadastro
npx expo start
```

O **`git fetch`** pergunta à nuvem que branches existem, sem juntar nada. O `switch` traz a branch da outra pessoa para o seu computador. Terminou a revisão? `git switch main`.

Combinem quem mexe em cada arquivo. Os dois no mesmo arquivo, ao mesmo tempo, dá conflito. No `app/(abas)/_layout.js`, deixem uma aba por linha: cada pessoa acrescenta a sua sem misturar com a outra.

## Para o app crescer

### Uma aba nova

1. Em `app/(abas)/`, crie o arquivo da tela, como `favoritos.js`
2. No `app/(abas)/_layout.js`, acrescente a linha da aba, antes da `sobre`
3. Rode `npx expo start -c`

```jsx
// Aba Favoritos (a rota "/favoritos").
import { StyleSheet, Text } from 'react-native';
import { Tela } from '@/components/ui';
import { fonte, useTema } from '@/theme';

export default function Favoritos() {
  const { cores } = useTema();
  return (
    <Tela>
      <Text accessibilityRole="header" style={[estilos.titulo, { color: cores.texto }]}>
        Favoritos
      </Text>
    </Tela>
  );
}

const estilos = StyleSheet.create({
  titulo: { fontSize: fonte.titulo, fontWeight: 'bold' },
});
```

```jsx
<Tabs.Screen name="favoritos" options={{ title: 'Favoritos', tabBarIcon: iconeDaAba('heart-outline') }} />
```

Os nomes dos ícones do Ionicons estão em [icons.expo.fyi](https://icons.expo.fyi): escolha a família **Ionicons** e use o nome que termina em `-outline`, como nas outras abas.

### Uma tela por cima, como o Detalhe do Projeto 6

1. Em `app`, crie a pasta `detalhe` e, dentro dela, o arquivo `[id].js`, com os colchetes
2. No `app/_layout.js`, depois da linha `(abas)`, acrescente a linha da tela
3. Na tela que abre o Detalhe, chame o `router.push` dentro de uma seta, no `onPress`
4. Rode `npx expo start -c`

```jsx
// Tela Detalhe: um arquivo só atende todos os itens (a rota "/detalhe/1", "/detalhe/2"...).
import { StyleSheet, Text } from 'react-native';
import { Stack, useLocalSearchParams } from 'expo-router';
import { Tela } from '@/components/ui';
import { fonte, useTema } from '@/theme';

export default function Detalhe() {
  const { id } = useLocalSearchParams(); // o [id] do endereço, que chega como texto
  const { cores } = useTema();

  return (
    <Tela rolar comCabecalho>
      <Stack.Title>{'Item ' + id}</Stack.Title>
      <Text style={[estilos.nome, { color: cores.texto }]}>Você abriu o item {id}</Text>
    </Tela>
  );
}

const estilos = StyleSheet.create({ nome: { fontSize: fonte.titulo, fontWeight: 'bold' } });
```

```jsx
// no app/_layout.js
<Stack.Screen name="detalhe/[id]" options={{ title: 'Detalhe' }} />
```

```jsx
// na tela que abre o Detalhe
import { router } from 'expo-router';

<Pressable onPress={() => router.push('/detalhe/' + item.id)}>
```

| Pedaço | O que faz |
|---|---|
| `[id].js` | os colchetes fazem um arquivo só atender todos os endereços: `/detalhe/1`, `/detalhe/2`... |
| `useLocalSearchParams()` | lê o pedaço do endereço; o `id` chega como texto: use `Number(id)` para comparar com um número |
| `<Stack.Title>` | troca o título do cabeçalho desta tela; sem ele, vale o `'Detalhe'` do layout |
| `router.push('/detalhe/' + item.id)` | põe o Detalhe por cima, como uma carta a mais na pilha; o voltar do celular tira a carta |

Sem a seta, `onPress={router.push(...)}` abre a tela ao desenhar, e não no toque.

### Uma peça nova

Cada peça mora em `src/components/ui/`, com a lista das props no topo do arquivo, como as dos kits. A lista de componentes que o instrutor enviou mostra peças que ajudam. Como exemplo, o `Cartao`:

1. Em `src/components/ui/`, crie o arquivo da peça, como `Cartao.js`
2. No `src/components/ui/index.js`, acrescente a linha dela
3. Na tela, importe junto com a `Tela`: `import { Cartao, Tela } from '@/components/ui';`

```jsx
// Cartao: uma moldura com fundo de superfície, borda fina e cantos arredondados.
// Props:
//   children  o conteúdo do cartão
//   titulo    um título em cima do conteúdo (opcional), como 'Endereço'
//   style     estilo extra, como { flexDirection: 'row' } para pôr o conteúdo em linha
//   ...e props de acessibilidade, como accessible e accessibilityLabel, que o Cartao repassa
// Já vem com padding de 16 e gap de 8 entre os itens de dentro.
import { StyleSheet, Text, View } from 'react-native';
import { espaco, fonte, raio, useTema } from '@/theme';

export default function Cartao({ children, titulo, style, ...resto }) {
  const { cores } = useTema();
  return (
    <View
      style={[estilos.cartao, { backgroundColor: cores.superficie, borderColor: cores.borda }, style]}
      {...resto}
    >
      {titulo ? (
        <Text accessibilityRole="header" style={[estilos.titulo, { color: cores.texto }]}>
          {titulo}
        </Text>
      ) : null}
      {children}
    </View>
  );
}

const estilos = StyleSheet.create({
  cartao: {
    padding: espaco.md,
    gap: espaco.sm,
    borderRadius: raio.md,
    borderWidth: 1,
  },
  titulo: { fontSize: fonte.subtitulo, fontWeight: 'bold' },
});
```

```jsx
export { default as Cartao } from './Cartao';
```

```jsx
<Cartao titulo="Nenhum favorito ainda">
  <Text style={{ color: cores.textoSuave }}>Toque no coração de um item para guardar aqui.</Text>
</Cartao>
```

Duas regras das peças dos kits valem para as de vocês: nenhuma cor solta, só `cores.` do tema, e nenhum número solto de espaço ou letra, só `espaco.`, `raio.` e `fonte.`.

### Um pacote novo

Pacote novo entra sempre pelo `npx expo install`, com o nome dele, como `npx expo install expo-image-picker`. O Expo Go só abre pacotes que já vêm dentro dele: quase todos os que começam com `expo-` e os da documentação do Expo. Se o app mostrar `Cannot find native module`, o pacote não funciona no Expo Go: desinstale com `npm uninstall` e o nome dele, e fale com o instrutor.

## Quando aparece um erro

| A mensagem tem | Quer dizer | O que fazer |
|---|---|---|
| `Unmatched Route` | rotas guardadas de antes da mudança | `npx expo start -c` |
| `No route named "(abas)"` | a pasta está sem os parênteses | o mesmo `(abas)` na pasta e no `app/_layout.js` |
| `Unable to resolve` com `App` ou `index` | o `main` ainda aponta para o arquivo apagado | `"main": "expo-router/entry"` no `package.json` |
| `Unable to resolve` com `@/` | falta o `jsconfig.json`, ou o arquivo está em outra pasta | conferir o `jsconfig.json` e o caminho dentro de `src/`; `npx expo start -c` |
| `useTema só funciona dentro do TemaProvider` | o `TemaProvider` saiu do `app/_layout.js` | pôr de volta, em volta da `<Pilha />` |
| `Text strings must be rendered within a <Text>` | texto solto dentro de uma `View` | pôr num `<Text>` |
| `incompatible with this version of Expo Go` | o projeto e o Expo Go estão em versões diferentes | atualizar o Expo Go na loja; conferir `"expo": "~58` no `package.json` |
| `Something went wrong` | o celular não alcança o computador | mesmo Wi-Fi, **Permitir acesso** no Windows, ou `npx expo start --tunnel` |
| `Cannot determine the project's Expo SDK version` | faltou o `npm install`, ou é outra pasta | `cd` para a pasta do app e `npm install` |
| `Port 8081 is being used` | outro servidor ligado | `Y`, ou fechar o outro terminal |
| `LF will be replaced by CRLF` | aviso do Windows | nada: siga |
| `[rejected] main -> main (fetch first)` | o repositório foi criado com README | apagar o repositório e criar de novo, vazio |
| `remote origin already exists` | o endereço do GitHub já foi ligado | `git remote set-url origin` e o endereço certo |
| `destination path ... already exists` | essa pasta já existe ali | clonar em outra pasta |
| `GH013` | commit direto na `main`, com a regra ligada | `git switch -c` e um nome; push e pull request |
| `has no upstream branch` | primeiro push sem o `-u` | `git push -u origin` e a branch |
| `CONFLICT (content)` | a mesma linha mudou nas duas branches | escolher no VS Code, `git add .`, commit e push |
| `Unexpected token` no `<<<<<<<` | sobrou marca de conflito | apagar as três marcas |
| `Cannot find native module` | o pacote não vem no Expo Go | `npm uninstall` e o nome do pacote; falar com o instrutor |
