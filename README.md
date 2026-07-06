# Sprint-5-Aplicativos-moveis
# Testes de Aplicativos Moveis

## Descricao

Este projeto tem como objetivo o estudo e a pratica de testes de
aplicativos moveis. O conteudo aborda a execucao de testes em
emuladores por meio do Android Studio e em dispositivos fisicos
reais, incluindo uma introducao aos principais sistemas operacionais
mobile e suas particularidades no contexto de testes.

## Introducao aos Sistemas Operacionais Mobile

### Android

O Android e um sistema operacional mobile de codigo aberto,
desenvolvido e mantido pelo Google. Por ser open-source, permite
uma grande variedade de dispositivos, fabricantes e configuracoes de
hardware. Seus aplicativos sao desenvolvidos principalmente em Java
e Kotlin.

### iOS

O iOS e um sistema operacional mobile de codigo fechado, desenvolvido
pela Apple e exclusivo de seus dispositivos. Por ser limitado a uma
linha restrita de aparelhos, oferece maior padronizacao de hardware e
software. Seus aplicativos sao desenvolvidos principalmente em Swift
e Objective-C.

### Principais Diferencas

| Aspecto | Android | iOS |
| --- | --- | --- |
| Dispositivos | Grande variedade e fragmentacao de hardware | Linha limitada e controlada |
| Loja de aplicativos | Google Play Store | App Store |
| Personalizacao | Alta, permite personalizacoes pelo usuario e fabricantes | Baixa, ecossistema fechado e padronizado |
| Linguagens principais | Java, Kotlin | Swift, Objective-C |

### Por que as diferencas importam para os testes

As diferencas entre os sistemas operacionais impactam diretamente a
estrategia de testes. No Android, a fragmentacao de dispositivos, a
diversidade de versoes do sistema e as variacoes de resolucao de tela
exigem testes em multiplos ambientes. No iOS, a padronizacao reduz a
fragmentacao, mas ainda e necessario validar o comportamento em
diferentes versoes do sistema e tamanhos de tela.

## Testes com Android Studio

O Android Studio e a IDE oficial para o desenvolvimento de aplicativos
Android. Ele oferece ferramentas integradas para criacao, execucao e
depuracao de testes em emuladores e dispositivos fisicos.

### Android Virtual Device (AVD) Manager

O AVD Manager permite criar e gerenciar emuladores Android. Por meio
dele e possivel configurar dispositivos virtuais com diferentes
caracteristicas para ampliar a cobertura dos testes.

### Configurando emuladores

Ao criar um emulador, e possivel definir:

- Niveis de API diferentes, para testar compatibilidade entre versoes
  do Android.
- Tamanhos de tela e resolucoes variadas, para validar layout e
  interface.
- Perfis de hardware, simulando caracteristicas como memoria,
  processador e sensores.

### Executando testes em emulador x dispositivo fisico

| Ambiente | Vantagens | Limitacoes |
| --- | --- | --- |
| Emulador | Rapido de configurar, multiplos perfis, sem necessidade de hardware | Desempenho aproximado, sensores simulados |
| Dispositivo fisico | Comportamento real, sensores reais, condicoes reais de uso | Necessita dispositivo, configuracao manual |
