Análise Estratégica de Tráfego Urbano com SUMO

Este repositório contém os arquivos de configuração, redes e rotas utilizados na simulação microscópica de tráfego do projeto final para a interseção da Rod. Luiz Pizeta em Porto Ferreira, SP.

## Estrutura do Projeto
O projeto está dividido em três cenários evolutivos:
* **Cenário 1 (Caos Atual):** Topologia original utilizando regras de prioridade geométrica, evidenciando o estrangulamento das vias secundárias.
* **Cenário 2 (Sinalização Inicial):** Implementação de controle semafórico na topologia original, demonstrando o efeito de *spillback*.
* **Cenário 3 (Racionalização e Otimização):** Topologia alterada com fechamento de acessos conflitantes (Brasílio Cima e Baixo) e controle semafórico isolado otimizado.

## Como Executar
1. Instale o [Eclipse SUMO](https://eclipse.dev/sumo/).
2. Abra a interface do `SUMO-GUI`.
3. Navegue até a pasta do cenário desejado e abra o arquivo `base.sumocfg`.
4. Inicie a simulação.
