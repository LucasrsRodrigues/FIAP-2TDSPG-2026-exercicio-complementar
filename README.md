# Exercício Prático – React Native  
**Tema: Componentes Funcionais e JSX**

**Disciplina:** Desenvolvimento de Aplicativos Móveis  
**Turma:** 2TDSPG-2026  
**Data de entrega:** 02/03/2026
**Valor:** 2,0 pontos bônus

## Objetivo do Exercício

Praticar a criação e composição de **componentes funcionais** no React Native, utilizando corretamente **JSX**, **props**, organização de layout com Flexbox e estilização via `StyleSheet`.

O exercício deve ser feito **individualmente**.

## Enunciado – App “Contador de Presença” (simulador de aula)

Crie um aplicativo simples que simule o controle de **presença** em uma aula universitária.

A tela principal deve exibir:

- Nome da disciplina e data/horário da aula
- Nome do aluno (ou “Aluno Atual”)
- Um grande contador de presença (inicia em 0)
- Um botão “Presente” que incrementa o contador em +1 toda vez que for pressionado
- Um texto informativo que muda de acordo com o número de presenças (exemplos abaixo)

Exemplos de mensagens dinâmicas (use condicionais):

- 0 presenças → “Ainda não marcou presença hoje”
- 1 presença → “Presença marcada! 🎉”
- 2–5 presenças → “Você está participando bastante hoje!”
- 6+ presenças → “Cuidado para não exagerar nas confirmações 😅”

## Requisitos Mínimos

1. Usar **apenas componentes funcionais** (sem componentes de classe)
2. Criar **pelo menos 4 componentes funcionais distintos**:
   - `Header` (nome da disciplina, data, etc.)
   - `StudentInfo` (nome do aluno ou título “Aluno Atual”)
   - `PresenceCounter` (número grande + mensagem dinâmica)
   - `PresenceButton` (botão que incrementa a contagem)
3. Gerenciar o estado do contador com o hook `useState`
4. Utilizar os seguintes componentes do React Native:
   - `View`, `Text`, `TouchableOpacity` (ou `Pressable`), `StyleSheet`
   - (opcional, mas recomendado) `Image` para um ícone de check ou calendário
5. Layout **centralizado** na tela, com bom espaçamento e legibilidade
6. O app deve ser funcional: ao clicar no botão várias vezes, o contador e a mensagem devem atualizar corretamente

## Estrutura sugerida de componentes

```typescript
// Header.tsx
const Header = () => { ... }

// StudentInfo.tsx
const StudentInfo = ({ studentName }) => { ... }

// PresenceCounter.tsx
const PresenceCounter = ({ count }) => { ... }

// PresenceButton.tsx
const PresenceButton = ({ onPress }) => { ... }

// App.tsx (ou index principal)
const App = () => {
  const [count, setCount] = useState(0);
  // ...
}
```

## Critérios de Avaliação

| Item                                      | Pontos | Observação                                      |
|-------------------------------------------|--------|-------------------------------------------------|
| Uso correto de componentes funcionais     | 0,4    | Mínimo 4 componentes bem separados              |
| Gerenciamento de estado com useState      | 0,4    | Contador atualiza corretamente                  |
| Passagem de props entre componentes       | 0,3    | Ex: count e onPress                             |
| Estilização limpa e responsiva (StyleSheet)| 0,3    | Boa legibilidade, cores agradáveis, espaçamento |
| Mensagem dinâmica condicional             | 0,3    | Pelo menos 3 faixas de mensagem diferentes      |
| Organização do código (indentação, nomes) | 0,2    | Código legível e organizado                     |
| Extra: ícone/imagem + sombra no botão     | +0,3   | Bônus (máximo +0,3)                             |

## Código base para iniciar (copie e complete)

```jsx
import React, { useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, Image } from 'react-native';

const Header = () => {
  return (
    <View style={styles.header}>
      <Text style={styles.title}>Desenvolvimento Mobile</Text>
      <Text style={styles.subtitle}>Aula prática – 25/02/2026</Text>
    </View>
  );
};

// Complete os outros componentes aqui...

const App = () => {
  const [presencas, setPresencas] = useState(0);

  const marcarPresenca = () => {
    setPresencas(presencas + 1);
  };

  return (
    <View style={styles.container}>
      <Header />
      {/* Insira aqui os outros componentes */}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
  },
  header: {
    alignItems: 'center',
    marginBottom: 40,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#1e3a8a',
  },
  subtitle: {
    fontSize: 16,
    color: '#64748b',
    marginTop: 4,
  },
  // adicione mais estilos...
});

export default App;
