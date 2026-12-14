<div align="center">

<img src="assets/logo.png" alt="Spectra Wallpaper" width="128" />

# Spectra Wallpaper

**Sua área de trabalho, viva.**

Papéis de parede animados para o Windows 11: vídeo, efeitos, profundidade 3D e fluidos interativos, tudo desenhado pela GPU.

[![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white)](#-requisitos)
[![Rust](https://img.shields.io/badge/Feito%20em-Rust-CE422B?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-8E8AEA)](#)
[![Offline](https://img.shields.io/badge/funciona-offline-2FBF9B)](#-privacidade)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-freeware-F2B84B)](LICENSE.txt)

[English](README.md) · **Português (BR)**

</div>

---

## ✨ Destaques

- 🎞️ **Papéis de parede de vídeo e imagem**, com um diferente em cada monitor.
- 🧩 **Criador** com até **12 camadas de efeitos** empilháveis e áudio opcional.
- 🧊 **Criação 3D**: transforma qualquer imagem em um papel de parede com profundidade que acompanha o mouse (IA local).
- 🌊 **Fluidos 2D**: simulação de fluidos Navier-Stokes em tempo real na GPU, que reage ao mouse.
- 📚 **Biblioteca** com prévia animada, favoritos, busca e arquivos `.swpack` para compartilhar.
- 🎲 Modos **Aleatório** e 🌗 **Adaptativo**: o papel de parede troca sozinho, por sorteio ou de dia/noite.
- 🔋 **Economia inteligente**: pausa em jogos, janelas em tela cheia, tela bloqueada e (opcional) bateria.
- 🪟 **Integração com o Windows 11**: modo claro/escuro e cor de destaque sem sair do app.
- 🔒 **Privado**: funciona offline e não envia dados.

## 💡 O que ele tem de diferente

- **Gratuito, sem conta e sem loja**: um único instalador, funciona offline.
- **3D em poucos cliques**: solte uma imagem e o mapa de profundidade é gerado para você, sem editor para aprender.
- **Fluidos prontos para usar**: aba própria com estilos, paletas e controles de física.
- **Dia e noite, incluindo o Windows**: troca o papel de parede por horário ou nascer/pôr do sol e pode trocar também o tema claro/escuro do Windows.
- **Blur enquanto você trabalha**: o papel de parede desfoca atrás das janelas e volta nítido na área de trabalho.
- **Cuidado com telas OLED**: deslocamento periódico dos pixels do papel de parede.

## 📚 Recursos

### Biblioteca
Miniaturas, **prévia animada ao passar o mouse** (com os efeitos reais), favoritos, busca por nome ou autor, filtros e ordenação. **Aplicar em** cada monitor com um clique, além de Editar, Duplicar, Renomear, Exportar e Excluir. Seleção em lote, importação de arquivos `.swpack`, packs `.zip` e pastas (com validação) e packs de exemplo para começar.

### Criador
Arraste um vídeo ou imagem, escolha o **ajuste** (Preencher, Ajustar, Esticar, Centralizar, Lado a lado) e o FPS, adicione **áudio** (um arquivo ou o som do próprio vídeo) e empilhe camadas de efeitos. Use **Testar no monitor** para ver tudo ao vivo no desktop de verdade, sem salvar, e depois **Salvar pack**. O seu trabalho fica guardado num rascunho automático.

### Efeitos (18)

| Grupo | Efeitos |
|---|---|
| **Cor e luz** | Correção de cor · Vinheta · Brilho (bloom) · Raios de luz |
| **Clima e partículas** | Chuva · Neve · Neblina · Poeira · Vagalumes · Brasas |
| **Deformação e movimento** | Ondulação de água · Distorção de calor · Paralaxe com o mouse · Avançar pela estrada (retrô) |
| **Informação e áudio** | Relógio (4 estilos) · Data · Visualizador de áudio (EQ, 11 estilos) |
| **Interativo** | Fluido 2D |

Todos têm controles deslizantes ao vivo, podem ser reordenados, ligados/desligados e combinados.

### Criação 3D
Um mapa de profundidade é estimado localmente com o **Depth Anything V2 Small** (ONNX Runtime) e usado num efeito de paralaxe. Três controles: **Força do 3D**, **Margem da borda** (menos fantasma) e **Foco** (o plano que fica parado). Teste ao vivo no seu papel de parede antes de salvar.

### Fluidos 2D
Estilos prontos (Neon Clássico, Cyberpunk, Fogo Líquido, Oceano, Aurora, Fumaça Sutil), 7 paletas de cores, relevo líquido 3D, bloom, controle total da física (dissipação, vorticidade, pressão, qualidade da grade) e interação com o mouse, com salpicos automáticos quando ele está parado.

### Aleatório e Adaptativo
- **Aleatório**: papel de parede aleatório (todos os packs ou só favoritos, um por monitor) e efeito aleatório; troca ao iniciar o Windows ou a cada N minutos/horas.
- **Adaptativo**: papéis de parede claros de dia e escuros de noite, por **horários fixos**, **nascer e pôr do sol** (calculado offline pelas suas coordenadas) ou **seguindo o tema do Windows**. Também pode trocar o tema claro/escuro do Windows e devolve tudo como estava ao ser desligado.

### Desempenho e conforto
- Pausa por monitor quando uma janela em tela cheia ou maximizada o cobre.
- **Modo jogo**: pausa todos os monitores enquanto um jogo está aberto.
- **Blur automático** quando há janela aberta (estilo KDE Plasma; `Win+D` devolve a imagem nítida).
- **Proteção OLED** (deslocamento de pixels).
- Ícone na bandeja com menu de packs por monitor e Pausar.
- Interface em Português (Brasil) e English, temas personalizáveis (sólidos e degradê) e presets de cores salvos.
- Backup e restauração da biblioteca (`.swlib`).

## 🖥️ Requisitos

- Windows 11 (64 bits)
- Placa de vídeo com suporte a DirectX 11
- Vídeos: **MP4 H.264** é o formato mais seguro (m4v, mov, wmv e webm também funcionam)
- Internet **uma única vez**, na primeira vez que usar a Criação 3D (cerca de 165 MB)

## 📥 Instalação

1. Baixe o `SpectraWallpaper_Setup_1.0.0.exe` na página de [**Releases**](../../releases).
2. Execute. A instalação é só para o seu usuário e não pede administrador.
3. Abra a **Biblioteca**, clique em **Adicionar exemplos** e aplique um pack no seu monitor.

O app fica na **bandeja do sistema**. Fechar a janela de configurações não fecha o app.

## 🚀 Começo rápido

1. **Criador** → arraste um vídeo ou imagem para a janela.
2. **Adicionar efeito** → escolha chuva, neblina, vinheta…
3. **Testar no monitor 1** → mexa nos controles e veja o papel de parede mudar ao vivo.
4. **Salvar pack** → ele vai para a sua Biblioteca, pronto para aplicar.

Quer profundidade? Abra a **Criação 3D**, solte uma imagem e mexa o mouse sobre a prévia.

Há um guia completo, passo a passo, no [**Manual do Usuário**](manual/Manual_Spectra_Wallpaper_PT.pdf).

<!--
## 🖼️ Capturas de tela
Coloque as imagens em docs/screenshots/ e remova os comentários deste bloco.

| Biblioteca | Criador |
|---|---|
| ![Biblioteca](docs/screenshots/biblioteca.png) | ![Criador](docs/screenshots/criador.png) |
| **Criação 3D** | **Fluidos 2D** |
| ![3D](docs/screenshots/3d.png) | ![Fluidos](docs/screenshots/fluidos.png) |
-->

## 🛠️ Compilando a partir do código

Você precisa do Windows 11, do [Rust](https://www.rust-lang.org/tools/install) (alvo MSVC) e das Build Tools do Visual Studio.

```powershell
cargo build --release
.\target\release\spectra-wallpaper.exe
```

Opções de linha de comando:

| Opção | O que faz |
|---|---|
| *(nenhuma)* | Abre na bandeja e mostra a janela de configurações |
| `--autostart` | Abre só na bandeja |
| `--config` | Abre só a janela de configurações |

### Gerando o instalador
Precisa do [NSIS 3](https://nsis.sourceforge.io/). Na raiz do projeto:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-installer.ps1
```

A saída é `dist\SpectraWallpaper_Setup_<versão>.exe`.

### Estrutura do projeto

| Caminho | Função |
|---|---|
| `src/ui.rs`, `src/tema.rs` | Janela de configurações (egui) e temas |
| `src/gfx.rs`, `src/efeitos.rs` | Renderizador Direct3D 11, shaders e o motor de camadas de efeitos |
| `src/pack.rs`, `src/thumb.rs` | Packs, importar/exportar (`.swpack`), miniaturas |
| `src/criar3d.rs`, `src/baixar.rs`, `src/sha256.rs` | Criação 3D, downloads seguros e conferência SHA-256 |
| `src/video.rs`, `src/audio.rs`, `src/espectro.rs` | Decodificação de vídeo, áudio e visualizador EQ |
| `src/economia.rs`, `src/aleatorio.rs`, `src/adaptativo.rs` | Pausas, modo aleatório e modo adaptativo |

Seus dados ficam em `%APPDATA%\SpectraWallpaper\` (`config.ini`, `log.txt`, `packs\`).

## 🔒 Privacidade

O Spectra Wallpaper funciona offline e não envia seus dados para lugar nenhum. O único acesso à internet é o **download único** na primeira vez que você usa a Criação 3D: ONNX Runtime (Microsoft, MIT) e o modelo Depth Anything V2 Small (Apache 2.0), por links fixos e com a integridade conferida por **SHA-256** antes do uso. A telemetria do ONNX Runtime fica desligada.

## 🧰 Solução de problemas

| Problema | O que fazer |
|---|---|
| O vídeo não abre ou fica preto | Converta para **MP4 H.264**. Vídeos 10 bits/HDR podem não abrir. |
| Não vejo a janela | Abra o ícone da bandeja (a seta `^` perto do relógio) e escolha **Configurações**. |
| O papel de parede parou | Veja o Modo jogo, as opções de Economia ou o Pausar do menu da bandeja. |
| A Criação 3D não inicia | Instale o *Visual C++ Redistributable (x64)*; a aba mostra um botão para baixar. |
| Qualquer outra coisa | Leia o `%APPDATA%\SpectraWallpaper\log.txt`. |

## 📄 Licença

Copyright © 2026 Sergio Crivelin (Sergio Tech). Todos os direitos reservados.

O Spectra Wallpaper é **gratuito para uso pessoal ou interno**. Vender, alugar, redistribuir ou modificar o programa, o nome, o ícone ou os temas que o acompanham exige autorização por escrito. É fornecido "como está", sem garantia. Veja o [LICENSE.txt](LICENSE.txt) (o texto em português prevalece; há um resumo em inglês).

### Componentes de terceiros
- [ONNX Runtime](https://github.com/microsoft/onnxruntime), Microsoft, licença MIT
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) (Small), Lihe Yang et al., Apache 2.0 (conversão ONNX da [onnx-community](https://huggingface.co/onnx-community/depth-anything-v2-small))
- As demais bibliotecas de código aberto estão listadas em `THIRD-PARTY-NOTICES.txt`

Windows é marca registrada da Microsoft Corporation. Este programa é independente, sem afiliação ou aprovação da Microsoft.

## 💜 Apoie

Se você gosta do Spectra Wallpaper, qualquer valor ajuda o projeto a continuar evoluindo: [LivePix](https://livepix.gg/sergiotech) ou PayPal (pela aba **Sobre** do app).

Contato: spectra.sergiotech@gmail.com

<div align="center">

Feito com 💜 por **Sergio Tech**

</div>
