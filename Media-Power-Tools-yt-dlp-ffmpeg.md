# ⚡ Media Power Tools • yt-dlp & FFmpeg Mastery

Guia definitivo para download e manipulação profissional de vídeos, áudios e transmissões em alta resolução.

---

## 🟢 1. yt-dlp: Download em Qualidade Máxima

O **yt-dlp** é o fork mais avançado e ativo do youtube-dl, compatível com YouTube, Twitch, Instagram, Twitter/X e mais de 1.000 plataformas.

### 📥 Instalação Rápida
- **Windows (winget)**: `winget install yt-dlp.yt-dlp`
- **Linux**: `sudo dnf install yt-dlp` ou `sudo apt install yt-dlp`
- **Interface Gráfica (Opcional)**: [yt-dlp-gui no GitHub](https://github.com/kannagi0303/yt-dlp-gui)

### 🚀 Comandos Essenciais

```bash
# Baixar o vídeo na MELHOR resolução possível (mesclando vídeo + melhor áudio via ffmpeg)
yt-dlp -f "bv*+ba/b" --merge-output-format mp4 "LINK_DO_VIDEO"

# Extrair apenas o ÁUDIO em MP3 na melhor taxa de bits (320kbps)
yt-dlp -x --audio-format mp3 --audio-quality 0 "LINK_DO_VIDEO"

# Baixar uma Playlist inteira numerando os arquivos em ordem
yt-dlp -o "%(playlist_index)s - %(title)s.%(ext)s" "LINK_DA_PLAYLIST"

# Listar todos os formatos e resoluções disponíveis para um link
yt-dlp -F "LINK_DO_VIDEO"

# Baixar incluindo Legendas automáticas em português
yt-dlp --write-auto-subs --sub-lang "pt" --convert-subs srt "LINK_DO_VIDEO"
```

---

## 🟢 2. FFmpeg: Processamento e Conversão Ultrarrápida

O canivete suíço dos formatos de áudio e vídeo:

```bash
# Converter vídeo para MP4 sem perda de qualidade (cópia direta de streams)
ffmpeg -i video.mkv -codec copy video.mp4

# Cortar um trecho do vídeo sem recodificar (instantâneo)
ffmpeg -ss 00:01:30 -to 00:02:45 -i entrada.mp4 -c copy saida.mp4

# Comprimir vídeo mantendo excelente qualidade visual (CRF 23)
ffmpeg -i entrada.mp4 -vcodec libx264 -crf 23 -preset slow -acodec aac saida_leve.mp4

# Extrair áudio de qualquer vídeo sem perdas
ffmpeg -i video.mp4 -vn -c:a copy audio.m4a
```
