# Jarvis — Assistente de voz Android

Projeto Android nativo em Kotlin/XML. Abra a pasta no Android Studio e sincronize o Gradle.

## Requisitos
- Android Studio com JDK 17.
- Android 9 (API 28) ou superior.
- Serviço de reconhecimento de voz instalado/ativado no aparelho.
- O reconhecimento e TTS em pt-BR dependem dos pacotes de idioma instalados no dispositivo.

## Comandos
- “Jarvis, hora da diversão”: abre o app X; se ausente, abre x.com.
- “Jarvis, clipe isso”: solicita captura pelo AccessibilityService.
- “Jarvis, salvar essa situação”: orienta a usar o gravador de tela nativo nas Configurações rápidas.
- “Jarvis, me encontra uma resposta”: abre pesquisa web por voz.
- “Jarvis, chame [nome] [mensagem opcional]”: abre o seletor de compartilhamento com a mensagem para o usuário escolher o app e confirmar.

## Ativação inicial
1. Instale e abra o app.
2. Toque em **Ativar / Ouvir** e permita o microfone.
3. Para screenshots, toque em **Ativar serviço de captura** e habilite “Jarvis - Captura de tela” em Acessibilidade.
4. Opcional: toque em **Configurações de bateria** e ajuste a restrição do app se o fabricante permitir.
5. Ative “Escuta ativa” para o app voltar a ouvir depois de falar. Desative ou toque em “Parar / Dormir” para interromper.

## Limitações importantes do Android
- O Android não permite que um app comum mantenha o microfone aberto indefinidamente em segundo plano. Este projeto escuta enquanto a Activity está em uso; ao sair/fechar a tela, o sistema pode interromper a sessão. Não é um assistente sempre ativo com a tela apagada.
- A captura via AccessibilityService exige habilitação manual explícita pelo usuário. A API de screenshot global depende do suporte do sistema e pode falhar em alguns aparelhos, telas protegidas ou versões modificadas.
- Gravação de tela: a API MediaProjection exige uma confirmação do sistema a cada sessão e, nas versões recentes, um foreground service do tipo `mediaProjection`. Para manter o projeto simples e compatível entre fabricantes, este comando abre as Configurações para o usuário iniciar o gravador nativo. Nenhuma gravação é iniciada escondida.
- O comando “chame” não envia mensagens nem escolhe um contato automaticamente. Abre o compartilhamento para revisão e confirmação. O nome reconhecido é usado no título do seletor; para evitar enviar a uma pessoa errada, selecione o contato/app manualmente.
- A permissão `QUERY_ALL_PACKAGES` foi evitada. O manifesto declara consultas específicas ao X e intents de compartilhamento.
- O botão de bateria abre a tela do sistema. Não é garantido que ignorar otimizações seja necessário ou permitido em todos os aparelhos.

## Gerar APK
No Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.
Para publicar, configure assinatura e política de privacidade apropriadas.

## Compatibilidade
Configuração inicial: AGP 8.9.2, Kotlin 2.1.20, compileSdk 35, minSdk 28. O Android Studio pode solicitar a instalação do SDK 35 e JDK 17.
