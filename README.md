# world.execute(me); em ASCII

Um videoclipe para o terminal do Windows, feito em C# com NAudio. Esta versão continua o [projeto de Kritzkingvoid](https://github.com/Kritzkingvoid/Execute.SingAlone-Me-) para a música **world.execute(me);**, da Mili. Veja também o [vídeo original](https://www.youtube.com/watch?v=uZJgKQ6dTc4).

![Trechos da animação com o coração dividido, o olho, o túnel e o eclipse](preview.gif)

As ondas separam o coração em dois, os fragmentos viram uma tempestade de bits e a simulação entra em colapso. Os medidores nas laterais acompanham o volume da gravação. A prévia acima reúne trechos curtos sem áudio.

## Como assistir

No Windows com .NET Framework 4.7.2 ou superior, baixe ou clone este repositório e abra **Run.cmd**. Na primeira vez, o script usa o compilador do .NET Framework e baixa o NuGet e as dependências pela internet. Use uma janela de pelo menos 80 × 25 caracteres para ver os detalhes. O mínimo é 40 × 14.

- Arraste seu MP3 para **Run.cmd** para começar com som.
- Outra opção é salvar a faixa como `ghost.mp3` na raiz do projeto ou junto ao executável em `Execute.SingAlone(Me)\bin\Release`. Abra **Run.cmd** e pressione **Enter** ou digite `run world.exec`.
- Sem arquivo de áudio, o programa oferece uma prévia silenciosa. O repositório não inclui a música.
- **Espaço** pausa ou continua. **Esc** encerra.

### Ir direto à segunda metade

No PowerShell, a partir da raiz do projeto, execute um dos comandos abaixo.

```powershell
.\Run.cmd --from 113
.\Run.cmd "C:\Musicas\minha-faixa.mp3" --from 113
.\Run.cmd --preview --from 113
.\Run.cmd --frame 113
```

O último comando imprime um único quadro. A montagem foi ajustada para uma gravação de aproximadamente 3min32s, com apoio das [marcações de tempo da versão de álbum](https://www.lyricdown.com/lrc/mili-world-execute-me-1039162). Se sua cópia tiver dois segundos de silêncio a mais na abertura, use `--offset 2`. Valores negativos adiantam a imagem. Use ponto para frações de segundo.

## Desenvolvimento

- `Lyrics.cs` lista as entradas em segundos e carrega os desenhos originais de `textFiles`.
- `Timeline.cs` seleciona a entrada e calcula o progresso a partir da posição de reprodução.
- `Scenes.cs` desenha as animações. `Stage.cs` envia cada quadro completo ao console do Windows.
- `Program.cs` controla a reprodução, as teclas e a leitura do nível do áudio.

Após editar o código, recompile com o primeiro comando. O segundo também compila e verifica a sequência completa em três tamanhos de terminal, sem reproduzir áudio.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\test.ps1
```

Também é possível abrir a solução no Visual Studio com suporte ao .NET Framework 4.7.2 e restaurar os pacotes NuGet.
