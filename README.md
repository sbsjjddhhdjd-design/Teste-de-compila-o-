# Teste-de-compila-o- — FNF 0.8.5 APK Android (Botplay ativado) 📱🤖

Este repositório compila **na nuvem** (GitHub Actions) o APK Android do
[Friday Night Funkin'](https://github.com/FunkinCrew/Funkin) oficial, com o
**Botplay ativado por padrão** (`botPlayMode: true`) — ou seja, em qualquer
música o jogo toca sozinho, sem precisar ativar nada no menu.

## Como usar (passo a passo)

1. Vá na aba **Actions** deste repositório e habilite os workflows, se necessário.
2. Clique no workflow **"Build FNF Android APK (Botplay)"**.
3. Clique em **"Run workflow"**, confira os parâmetros:
   - **Versão do FNF**: tag do repositório oficial (padrão: `v0.8.5`);
   - **Ativar Botplay por padrão**: deixe marcado;
   - **Incluir armv7 (32 bits)**: deixe desmarcado (APK só arm64; marcar dobra o tempo de build).
4. Clique em **Run workflow** e aguarde (a primeira compilação leva de ~40 min até ~1h30;
   as próximas são mais rápidas graças ao cache).
5. Ao final, abra a execução concluída e baixe o APK na seção **Artifacts**
   (`Funkin-vX.Y.Z-botplay-android`).
6. Copie o APK para o celular e instale (é preciso permitir "fontes desconhecidas").

> Também é possível disparar pela linha de comando:
> ```bash
> gh workflow run build.yml --ref main -f fnf_version=v0.8.5 -f enable_botplay=true
> ```

## O que o workflow faz

O arquivo [.github/workflows/build.yml](.github/workflows/build.yml) executa, resumidamente:

1. **Baixa o código-fonte oficial** (`FunkinCrew/Funkin`, tag `v0.8.5`) com os
   submódulos `assets/` e `art/`;
2. **Ativa o Botplay por padrão** com dois `sed` em
   `source/funkin/play/PlayState.hx`:
   ```diff
   - public var isBotPlayMode:Bool = false;
   + public var isBotPlayMode:Bool = true;

   - isBotPlayMode = params.botPlayMode ?? false;
   + isBotPlayMode = params.botPlayMode ?? true;
   ```
   (o passo falha de propósito se o padrão não for encontrado, então mudanças
   futuras no código do FNF não passam despercebidas);
3. **Instala a toolchain Haxe** exatamente como o CI oficial do FunkinCrew
   (Haxe 4.3.6 + forks `funkin-patches` do `haxelib`/`hmm` + `hmm install`);
4. **Instala o Android SDK/NDK** (`build-tools;35.0.0`, `platforms;android-29/35`,
   `ndk;29.0.13113456` — conforme o
   [COMPILING_MOBILE.md oficial](https://github.com/FunkinCrew/Funkin/blob/main/docs/COMPILING_MOBILE.md))
   e roda o `lime setup android` não-interativo;
5. **Compila o APK** com `lime build android -release` (flags:
   `-DNO_FEATURE_MOBILE_ADVERTISEMENTS -DEXCLUDE_ARMV7`);
6. **Assina o APK** com uma keystore de testes gerada na própria execução
   (zipalign + apksigner);
7. Publica o APK assinado como artifact.

## Observações importantes

- **Requisitos do celular**: Android 9+ (minSdk 28) e processador **64 bits**
  (arm64). Se precisar de aparelhos 32 bits antigos, marque a opção
  `include_armv7` ao rodar o workflow.
- **Assinatura**: como a keystore é gerada a cada execução, **cada APK tem uma
  assinatura diferente**. Ao trocar de APK, desinstale a versão anterior antes
  de instalar a nova (o Android não deixa atualizar app com assinatura diferente).
- O jogo é grande (~1,5 GB de assets): o download/instalação do APK e a primeira
  abertura do jogo podem demorar.
- O Botplay continua podendo ser desligado manualmente no menu de pausa do jogo
  ("Botplay Mode"); ele apenas **começa ligado** por padrão.
- Assets e código do FNF são propriedade do Funkin' Crew — veja as licenças em
  [Funkin](https://github.com/FunkinCrew/Funkin) e
  [Funkin.assets](https://github.com/FunkinCrew/Funkin.assets/blob/main/LICENSE.md).
  Este repositório só automatiza a compilação para uso pessoal.
