# Plano de desenvolvimento — versão mouse

## Objetivo

Permitir que o usuário explore uma representação 3D de Belo Horizonte usando um mouse convencional, com controle previsível de ângulo e aproximação. A modalidade serve como experiência independente e alternativa à navegação por gestos.

## Contexto

O protótipo de vista aérea já foi aberto e demonstrado em tela cheia, incluindo arraste com o mouse e zoom pela roda de rolagem. O projeto visual utiliza vias e contornos de edificações; alturas estimadas e relevo aproximado são aspectos a documentar e revisar.

## Arquitetura conceitual

```mermaid
flowchart LR
  A[Mouse] --> B[Eventos de arraste e roda]
  B --> C[Controle da câmera virtual e limites]
  D[Geometria urbana 3D] --> E[TouchDesigner / renderização]
  C --> E
  E --> F[Monitor ou projeção]
```

## Roadmap

- [ ] Consolidar controle de ângulo por clique e arraste.
- [ ] Ajustar sensibilidade, limites de zoom e amortecimento de movimento.
- [ ] Definir uma vista inicial e um comando claro de retorno.
- [ ] Preservar consistência visual entre as versões mouse e câmera.
- [ ] Documentar procedência e limitações da representação geográfica.
- [ ] Validar leitura visual, desempenho e controles em diferentes resoluções.

## Critérios de validação

- Arraste e rolagem não provocam mudanças abruptas ou perda da cena.
- A câmera mantém ângulos e limites de aproximação utilizáveis.
- É possível iniciar e explorar a experiência sem câmera.
- A navegação é verificável com mouse comum e monitor ou projeção.

**Escopo:** plano de desenvolvimento; nenhum arquivo de execução, dado bruto, modelo ou gravação é publicado aqui.
