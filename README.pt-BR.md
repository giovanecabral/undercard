# Undercard

**Um jogo de carreira de MMA.** Você monta o lutador, comanda o camp, decide o corner e vive a vida em volta do cage. As lutas são assistidas, não jogadas, e passam como uma transmissão de TV.

> **Estado:** em desenvolvimento (pré-alfa). Sem data de lançamento.
> **Plataformas previstas:** PC (Steam) primeiro, depois iOS e Android.
> **Idiomas:** português do Brasil, inglês e espanhol.

[Read in English](README.md)

## O que é

Undercard é o nome do card preliminar, as lutas que abrem um evento. A carreira é essa subida: das primeiras lutas num evento regional até a luta principal da liga mundial, enquanto o corpo do lutador aguentar.

A maioria dos jogos de luta cobra execução. O Undercard cobra decisão. Não existe botão de soco. Quando o gongo toca, o lutador luta com o que o camp deu a ele e com o que o corner pediu.

## O que já existe na versão de desenvolvimento

**Noite de luta**
- Lutas resolvidas round a round por um motor de simulação e mostradas como transmissão: placar, destaques, replay em câmera lenta do fim, anúncio oficial.
- O corner: antes do primeiro round e em cada intervalo você escolhe um de seis planos, com 20 segundos no relógio e a leitura do técnico.
- Decisão lida nos cartões de três juízes: unânime, dividida ou majoritária.
- Sem barra de vida. O dano aparece no corpo do lutador e numa pequena silhueta.

**Carreira**
- Oito categorias de peso e sete degraus, do evento regional ao cinturão mundial.
- Sem limite de lutas. A carreira acaba quando o corpo, a conta bancária ou a liga decidem, ou quando você escolhe.
- Legado: hall da fama, e o lutador aposentado pode voltar como técnico do próximo, no mesmo mundo.

**A vida fora do cage**
- Uma semana é um turno: seis vagas pra treino, descanso e pessoas.
- Nove tipos de treino, dieta e corte de peso, lesões com escolha de tratamento.
- Dinheiro com função: casas, transporte, equipamento, equipe de oito papéis, patrocinadores.
- Rede social, e família, amigos, parceiro, rivais e equipe com traços e memória.
- 234 eventos de vida com escolha e consequência, a maioria ligada ao estado da carreira.

**Um mundo que anda sozinho**
- 560 lutadores gerados e 29 lendas, todos fictícios. Nenhum atleta ou organização real aparece no jogo.
- Ranking, estreantes, aposentadorias e trocas de cinturão acontecem com ou sem você.

## Previsto, ainda fora da versão

- Chão animado por inteiro (hoje as trocas de posição e as finalizações usam corte de câmera).
- Locutor.
- Modo online assíncrono.
- Acesso antecipado na Steam com roteiro público. Veja o [ROADMAP.md](ROADMAP.md).

## Tecnologia

- Unity 6, Universal Render Pipeline.
- Todas as regras do jogo ficam numa biblioteca em C# puro, sem depender do motor gráfico. O Unity desenha o resultado e lê os comandos; nunca decide nada.
- A simulação é determinística: a mesma semente e as mesmas decisões dão a mesma luta e a mesma carreira, o que deixa toda luta repetível e testável.
- Suítes de teste automático rodam fora do motor gráfico, inclusive uma conferência de paridade exata com o motor de referência de onde a simulação da luta foi portada.

## Sobre este repositório

Aqui é a casa pública do projeto: novidades, roteiro e sugestões. O código-fonte do jogo é privado.

- Achou um problema ou tem uma ideia? [Abra uma issue](../../issues/new/choose).
- O material de terceiros usado pelo jogo está em [CREDITS.md](CREDITS.md).

## Licença

© 2026 Giovane Cabral. Todos os direitos reservados. O Undercard é um jogo comercial em desenvolvimento e não é código aberto.
