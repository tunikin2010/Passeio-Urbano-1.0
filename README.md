# Passeio Urbano

Jogo de direção 3D para celular, na horizontal. É um site estático: não precisa de servidor nem de instalação.

## Arquivos
- `index.html`: o jogo (código, estilos, modelos 3D e texturas, todos gerados pelo próprio código)
- `js/three.min.js`: biblioteca Three.js r128
- `fonts/`: fonte Barlow Semi Condensed
- `licencas/`: licenças da biblioteca e da fonte
- `.nojekyll`: arquivo vazio para o GitHub Pages servir tudo como está

O jogo não tem arquivos de som, modelos 3D ou imagens separados.

## O que há no jogo
- Um único mapa ligado por estrada (Matão, Saara, Nova York, Rio e Japão), garagem, concessionária e perseguição policial.
- Trânsito com carros, vans, ônibus e caminhões.
- Modo corrida com seis adversários, no cenário do trecho onde você está.
- Climas (botão **CLIMA**): automático, sol, chuva, calor e neve.
- Código secreto no canto da garagem/loja (vale uma vez por aparelho).

## Publicar no GitHub Pages (grátis)
1. Crie uma conta em https://github.com e entre.
2. Toque em **+** > **New repository**. Nome: `passeio-urbano`. Marque **Public** e crie.
3. Na página do repositório, abra **uploading an existing file** (ou **Add file > Upload files**).
4. Extraia o ZIP e envie **o conteúdo da pasta** `passeio-urbano`: `index.html`, `README.md` e as pastas `js`, `fonts` e `licencas`. O `index.html` precisa ficar na raiz, não dentro de outra pasta. Arrastar pastas funciona melhor num computador.
5. Toque em **Commit changes**.
6. Vá em **Settings > Pages**. Em **Source**, escolha **Deploy from a branch**; em **Branch**, `main` e `/ (root)`; toque em **Save**.
7. Aguarde alguns minutos e atualize a página. O link será `https://SEU-USUARIO.github.io/passeio-urbano/`.

O `.nojekyll` é opcional neste projeto (arquivos ocultos podem não aparecer no envio).

## Salvamento
O progresso fica no navegador de cada aparelho. Cada pessoa tem o seu. O progresso feito dentro do Claude **não passa** para o novo link. Limpar os dados do navegador ou usar aba anônima apaga o progresso.

## Atualizar
Envie o novo `index.html` por cima do antigo e confirme. Mantenha o mesmo endereço para não perder o progresso salvo.

## Se algo falhar
- Erro 404: confira se o `index.html` está na raiz e espere mais alguns minutos.
- Tela sem o jogo: confira se `js/three.min.js` foi enviado.
