# Como abrir o Dokstar no Mac

Funciona em qualquer Mac com macOS 10.12 ou mais novo, com chip Intel ou Apple (M1, M2, M3, M4...).

1. Baixe o **Dokstar-mac.zip** e dê dois cliques nele. Aparece o **Dokstar** (o app).
2. Arraste o **Dokstar** para a pasta **Aplicativos** (opcional, mas recomendado).
3. **Na primeira vez**, clique no Dokstar com o **botão direito** (ou Control + clique) e escolha **Abrir**. Na janela que aparecer, clique em **Abrir** de novo.
   - No macOS 15 (Sequoia) ou mais novo, se só aparecer "Concluído" ou "Mover para o Lixo": clique em **Concluído**, abra **Ajustes do Sistema > Privacidade e Segurança**, desça até o aviso do Dokstar e clique em **Abrir Mesmo Assim**. Confirme com a sua senha.
4. Pronto. Das próximas vezes é só dar dois cliques.

Isso acontece porque o jogo ainda não tem a assinatura paga da Apple (US$ 99 por ano). Não é vírus.

**Se aparecer "o Dokstar está danificado":** abra o app **Terminal** e cole:

```
xattr -cr /Applications/Dokstar.app
```

(Se o Dokstar não estiver em Aplicativos, digite `xattr -cr ` com espaço e arraste o app para dentro do Terminal.) Depois abra de novo.

## Controles

- **Controle (Xbox, PlayStation, 8BitDo, iPega...):** conecte por Bluetooth ou cabo, funciona igual ao celular.
- **Teclado:** A/D andar, W/S mirar, Espaço pular, J atacar (segure para carregar), K secundária, Shift rolar, Q/R/O skills, Y ultimate, H curar, E interagir, Tab mochila, Esc pausa. Dá para trocar as teclas em Ajustes > Configurar controle.
- **Mouse:** botão esquerdo ataca, direito usa a secundária.
- **Tela cheia:** F11, Alt+Enter ou Cmd+Ctrl+F. Também em Ajustes > Vídeo > Tela cheia.

O progresso fica salvo no Mac (separado do celular). O jogo avisa quando sair versão nova.
