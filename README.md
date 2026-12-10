# DX-Ball para Windows (via Pake)

Transforma o `dxball.html` num programa de Windows: janela própria, ícone na
barra de tarefas e no menu Iniciar, funcionando sem internet. O empacotamento
é feito pelo GitHub, então você não precisa instalar nada no seu computador.

## Passo a passo (só na primeira vez)

1. **Crie um repositório** no GitHub (pode ser privado), por exemplo `dxball-desktop`.
2. **Envie esta pasta inteira** para ele. Pelo site: *Add file → Upload files*,
   arraste tudo, inclusive a pasta `.github` (se o navegador esconder a pasta,
   use o GitHub Desktop).
3. **Coloque o jogo:** copie o seu `dxball.html` para a pasta `app/` e renomeie
   para `index.html`.
4. Assim que o `index.html` chegar ao GitHub, o build começa sozinho.
   Acompanhe na aba **Actions**. A primeira vez leva uns 15 minutos; as
   seguintes, uns 5.
5. Quando aparecer o ✅ verde, clique na execução e baixe **DXBall-Windows**
   na seção *Artifacts*. Dentro do .zip estão:
   - `DXBall_x.x.x_x64_….msi`: o instalador (cria atalho no menu Iniciar)
   - `DXBall.exe`: o executável avulso, sem instalar

## Para atualizar o jogo

Substitua o `app/index.html` e envie. O GitHub gera a nova versão sozinho.
Para escolher o número da versão: *Actions → Gerar DX-Ball para Windows →
Run workflow*, e preencha o campo de versão.

## Ajustes

No arquivo `.github/workflows/build-windows.yml`, no passo "Empacotar o DX-Ball":

- `--width 1000 --height 760`: tamanho da janela ao abrir
- `--fullscreen`: acrescente para abrir já em tela cheia
- `--title "DX-Ball"`: texto da barra de título
- `icon.ico`: troque pelo ícone que quiser (precisa ser .ico)

## Bom saber

- O app roda no WebView2 do Windows (o motor do Edge), que já vem no Windows 10/11.
- O recorde salvo no navegador **não** passa para o app; ele começa do zero.
- O `.exe` e o `.msi` não têm assinatura digital. O Windows pode mostrar o
  aviso azul do SmartScreen ("Mais informações → Executar assim mesmo"), e
  antivírus corporativos podem bloquear.
