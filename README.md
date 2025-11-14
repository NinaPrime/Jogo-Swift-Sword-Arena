# Jogo-Swift-Sword-Arena
Apple Developer Academy Senac 2025: Jogo para a atividade final do workshop.
Para jogar, basta extrair o zip e executar o código no x-code ou qualquer outro compilador de Swift.

Este projeto é um pequeno RPG de terminal escrito totalmente em Swift. Ele roda direto no complilador e permite batalhar contra inimigos, comprar itens, acumular buffs e evoluir o personagem.

Você controla um personagem com vida, dano base e inventário. Durante a aventura, enfrenta inimigos como Goblin, Zumbi e Golem, podendo usar ações de defesa, ataque ou itens.

O sistema de luta é simultâneo:
- você escolhe sua ação no turno,
- o inimigo escolhe a dele,
- ambas são resolvidas em ordem lógica.

Itens iguais acumulam entre si. Dois itens do mesmo tipo viram um item de nível superios com o efeito dobrado.

Batakhas concedem ouro, experiência e permitem comprar equipamentos e consumíveis na lojas. A cada ponto chave da aventura, o personagem sobre de nível e melhora seus atributos de dano e vida máxima.

O objetivo é sobreviver às batalhas e administrar bem seus recursos. 

Recursos principais

- Sistema de combate com ações simultâneas
- Buff cumulativo automático para itens suplicados
- Itens ofensivos, defensivos e utilitários
- Inimigos com padrões únicos (roubo de ouro, autocura, etc.)
- Level up com aumento de dano e HP
- Fluxo de texto totalmente no terminal
