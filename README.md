# Gerador de vídeos curtos 🎬

Scripts em Python que montam sozinhos vídeos verticais curtos (TikTok, Reels e Shorts) da série "E se...?", a partir de um roteiro em texto.

Projeto pessoal de automação. Hoje está parado, mas o código fica aqui como portfólio.

## O que ele faz
1. Lê o roteiro do vídeo, dividido em parágrafos, com as palavras de destaque marcadas.
2. Usa a narração gerada por IA e a transcrição dela para saber o tempo exato de cada palavra.
3. Desenha cada cena quadro a quadro (fundos, personagem mascote, efeitos e legendas sincronizadas com a voz).
4. Renderiza as cenas em paralelo e junta tudo com o áudio usando o ffmpeg.

## Tecnologias
- Python 3
- Pillow e NumPy para desenhar e animar os quadros
- ffmpeg para juntar as cenas e o áudio
- Narração e transcrição com IA (ElevenLabs)

## Estrutura
| Pasta ou arquivo | O que tem |
|---|---|
| `gerador/v3/engine.py` | Motor que monta as cenas e as legendas |
| `gerador/v3/art.py`, `fx.py`, `scenery.py` | Desenhos, efeitos e cenários |
| `gerador/v3/mascot.py`, `sidekick.py` | Personagens animados |
| `gerador/v3/align_stt.py` | Sincroniza as palavras com o áudio |
| `gerador/v3/<tema>/` | Roteiro e cenas de cada vídeo |
| `gerador/COMO_USAR.md` | Passo a passo para gerar um vídeo |
| `videos/` | Alguns vídeos prontos |

## O que eu aprendi
- Automatizar um processo repetitivo do começo ao fim
- Trabalhar com imagem, áudio e vídeo por código
- Organizar um projeto Python em módulos reaproveitáveis
