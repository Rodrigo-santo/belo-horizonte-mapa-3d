# Plano de desenvolvimento — versão câmera

## Objetivo

Criar uma forma intuitiva de navegar por uma representação 3D de Belo Horizonte utilizando movimentos das mãos captados por uma câmera e respostas visuais em tempo real. A interação deve funcionar tanto em um monitor quanto em uma instalação de projeção.

## Contexto

Um protótipo de gestos e visualização urbana no TouchDesigner já foi demonstrado. A etapa de desenvolvimento seguinte busca consolidar o reconhecimento de movimentos, melhorar a estabilidade da câmera virtual e documentar o funcionamento sem depender de arquivos privados.

## Arquitetura conceitual

```mermaid
flowchart LR
  A[Câmera local] --> B[Detecção e calibração]
  B --> C[Interpretação de gestos]
  C --> D[Controle da câmera virtual]
  E[Geometria urbana 3D] --> F[Renderização em tempo real]
  D --> F
  G[Entrada de intensidade sonora opcional] --> F
  F --> H[Monitor ou projeção]
```

## Roadmap

- [ ] Padronizar a entrada de câmera e a calibração para diferentes distâncias e iluminações.
- [ ] Definir gestos distintos para navegação, aproximação e retorno à vista inicial, com feedback visível.
- [ ] Atenuar tremores, movimentos involuntários e perda momentânea do rastreamento.
- [ ] Consolidar a geometria, os materiais e a iluminação da cena urbana.
- [ ] Oferecer efeitos visuais reativos a intensidade sonora, independentes do sistema de gesto.
- [ ] Validar em monitor e projeção, com possibilidade de usar mouse quando necessário.

## Critérios de validação

- Gestos reconhecidos de maneira consistente nas condições testadas.
- Navegação sem saltos bruscos quando a mão deixa o enquadramento.
- Nenhuma dependência de capturas persistentes ou identificação pessoal.
- Modo alternativo disponível quando a câmera não estiver acessível.

## Limites

O rastreamento depende de iluminação, enquadramento e câmera compatível. O mapa é representação visual aproximada, não instrumento cartográfico de precisão. As etapas acima são metas, não afirmação de conclusão integral.

Esta documentação não inclui código-fonte, vídeos, captura de câmera ou modelos originais.
